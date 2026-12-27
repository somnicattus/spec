# 17. 外部関数

ほとんどの Emela プログラムは標準ライブラリのプラットフォームエフェクト（`Std.Console`、`Std.Clock`、`Std.FileSystem`、`Std.Tcp`、`Std.Http`）だけを通して外界とやり取りするため、ホストコードを直接書かずにターゲット間の可搬性を保てます。標準ライブラリにないホスト機能――ネイティブ C ライブラリ、Node/Bun の API、あるいはホストへ Emela の関数を公開すること――が必要になったとき、`@external` と `@export` を使って境界を越えます（`[ext]`）。

外部関数は最後の手段として位置づけられ、厳格な境界の内側に閉じ込められます。

- ホストへの副作用を持つすべての外部関数は、コンパイラ定義の 2 つのエフェクトを `R` に追加します。そのモジュール固有の `External`（同じモジュールのハンドラだけが取り除ける）と、ホストエフェクト `Io`（エントリだけが提供する）です。
- `@external` を使う依存 Pome は、利用側プロジェクトの `Pome.toml` の `[external]` で明示的に許可しない限り使用できません（第 7 章、`[module.pome]`）。

この章では、`@external`、`pure fn`、ホスト型と境界型、`Io` と `External`、JS と C での非同期ホスト呼び出し、`@export` とエントリアダプタ、そして標準ライブラリ内部の `Rootstock` 層を解説します（`[ext]`、`[effect.host-access]`、`[effect.external]`、`[lib.layers]`）。

## 外部関数を宣言する

外部関数は、`@external` を付けて本体を持たない `fn` として宣言します（`[ext.decl]`）。

```emel
@external(js, "Math.sin")
@external(c, "sin")
pure fn sin(x: Float) -> Float

@external(js, "./audit.mjs", "writeLine")
@external(c, "./audit.c", "audit_write_line")
fn write_line(msg: String) -> () uses { ProcessHost }

@external(js, "./timer.mjs", "sleepMs")
@external(c, "./timer.c", "host_sleep")
suspend fn host_sleep(ms: Int) -> ()
```

- **明示的なシグネチャ。** コンパイラはホスト側の実装を見られないため、パラメータ型と戻り値型は必ず書きます。
- **言語とビルドターゲットの対応。** 各 `@external` にはホストの言語（`js`、`wasm`、`c`）を指定し、それぞれビルドターゲットの `js`、`wasm`、`native` に対応します。1 つの関数に同じ言語の注釈を 2 つ以上書くことはできません（E1302）。
- **2 つの引数形式。**
  - `(language, "name")` はホストのシンボルを直接参照します。JS では `globalThis` からドット区切りでたどる参照（`"Math.sin"` → `globalThis.Math.sin`、`[target.js.external]`）、C ではリンク時に解決されるシンボル（`"sin"`）です。
  - `(language, "file", "name")` は同梱のホストファイル（または `"node:fs"` のような JS モジュール指定子）を参照します。`./` または `../` で始まるパスは、その宣言を含む `.emel` ファイルからの相対パスとして解決されます。JS ではソースルート下の非 `.emel` ファイルが出力ディレクトリ（`emela_project/` や `emela_pomes/...`）へコピーされ、ネイティブでは指定した `.c` ファイルが出力 C と一緒にコンパイル・リンクされます（`[target.native.cc]`）。
- **到達性による検査。** ビルド対象ターゲットの注釈が欠けている場合、`emela build`・`run`・`test` においてエントリポイント（`main`、テスト、またはライブラリの公開関数）から*到達可能*なときだけコンパイルエラー（E5001）になります。ターゲットを選ばない `emela check` や言語サーバーはこの検査を行いません。

### `pure fn`：ホストへの副作用を持たない外部関数

`fn` の前に `pure` を付けると、プログラム外部の状態を読み書きせず結果が引数のみに依存する外部関数であることを宣言します（`[ext.decl]`、`[ext.call]`）。

- `pure fn` の呼び出しは `R` に**何も追加しません**。そのため `const` の初期化子や純粋なトレイト実装の中でも呼べ、`pub` にすれば他モジュールからも直接呼び出せます。
- `pure` は `suspend` でない `@external` 関数にだけ書けます（E5005）。また `pure fn` には空の `uses {}` を含め `uses` 節を書けません（E5002）。
- コンパイラはホスト側コードの純粋性を検証できないため、`pure fn` と宣言することの責任は宣言者が負います。
- `pure fn` に渡すコールバックの `R` は `Pure`（ホスト種別のみ。`Io`・`External`・ケイパビリティはいずれも不可）でなければなりません。`@borrowed` を付けても効果はなく警告（W5002）が出ます。

## `Io`、`External`、`Async`、ホスト種別

`pure` でない外部関数は、*どのモジュールが*ホスト呼び出しを所有するか、そして*どの種のホスト操作を行うか*を `R` に記録します（`[ext.call]`）。

| 宣言 | 意味 | 呼び出しが `R` に追加するもの |
|---|---|---|
| `pure fn` | 純粋なホスト計算 | なし |
| `fn`（`uses` 省略） | どのホストでも動くホスト副作用 | `Io`、そのモジュールの `External` |
| `fn ... uses { ProcessHost }` | ホスト種別を要するホスト副作用 | `Io`、そのモジュールの `External`、`ProcessHost` |
| `suspend fn` | 非同期のホスト操作 | `Async`、`Io`、そのモジュールの `External`、`uses` のホスト種別 |

外部関数の `uses` 節に書けるのはホスト種別（`ProcessHost`、`PageHost`、`[effect.host-kind]`）だけ、または省略のみです。外部関数の `uses` 節に `Async`、`Io`、他のエフェクト、集合型パラメータを書くとコンパイルエラー（E5002）になります。中断は `suspend fn` で、ホスト副作用は `pure` を省くことで表します。

### `External` と `Io` の役割分担

各モジュールには固有の組み込みエフェクト `External`（他モジュールからは `M.External` と表記、`[effect.external]`）があり、言語全体で共通のホストエフェクト `Io`（`[effect.host-access]`）があります。

```emel
# src/audit.emel

@external(js, "./audit.mjs", "appendLine")
@external(c, "./audit.c", "audit_append_line")
fn host_append(line: String) -> () uses { ProcessHost }

# 同じモジュール内の補助関数：R は { External, Io, ProcessHost }
fn write_tagged(tag: String, msg: String) {
  host_append("[#{tag}] #{msg}")
}

pub effect Audit {
  fn record(msg: String) -> ()
}

pub handler FileAudit: Audit {
  # このモジュールの External はハンドラ本体で取り除かれるが、
  # Io と ProcessHost は R に残る
  fn record(msg) {
    write_tagged("audit", msg)
  }
}
```

- **モジュール単位の封じ込め（`External`）。** `External` が取り除かれるのは、その同じモジュール内で宣言されたハンドラの `init`・`release`・操作本体の中だけです（`with` でも `main` でも他モジュールのハンドラでも取り除かれません）。`@external fn` を `pub` にしても、他モジュールからそのモジュールのハンドラ外で直接呼ぶことはできず、ホストアクセスは必ず名前付きエフェクトとハンドラを経由します。
- **純粋性の保証（`Io`）。** `FileAudit` の中で `External` が取り除かれても、`Io` は消えません。`with FileAudit { ... }` の `R` には `Io`（と `ProcessHost`）が残り続け、`main`・テスト・`@export`／`@entry` エントリまで伝播します。そのため `uses {}` と型付けされた関数が内部でハンドラを開いて密かにホストへアクセスすることはできません。

## ホスト型と境界型

### ホスト型（`[ext.host-type]`）

ホストオブジェクトへの不透明なハンドルは、引数もフィールドも持たない `@external type` で宣言します。

```emel
@external
type Handle
```

Emela は `Handle` の値を保持したり受け渡したりできますが、中身を覗くことも解放することもできません。ネイティブターゲットでは `@external type` は `void *` として境界を越えます。ホストハンドルが保持するリソースの解放は、常にハンドラの `release` ブロックから解放用の外部関数を呼んで行います（第 11 章、`[dyn.memory]`）。

### 境界型（`[ext.boundary]`）

`@external` や `@export` 関数のパラメータおよび戻り値に使えるのは、次の型だけです。

- `Int`、`Int64`、`UInt8`、`UInt`、`UInt64`、`Float`、`Bool`、`String`、`Bytes`（`Std.Bytes`）、`()`
- `Array[A]`（`Std.Array`）。ただし `A` は関数型以外の境界型（`Array[Bytes]` や `Array[Array[Int]]` も可）
- `@external type` で宣言された型
- パラメータと戻り値がすべて境界型である関数型（コールバック）

`List` やユーザー定義の `type`・`enum` は直接渡せないため、ハンドラの中で変換します。

| Emela の型 | JS の値（`[target.js.value]`） | C のパラメータ（`[ext.boundary]`） | C の戻り値（`[ext.boundary]`） |
|---|---|---|---|
| `Int` / `Int64` | `number` / `bigint` | `int32_t` / `int64_t` | `int32_t` / `int64_t` |
| `UInt8` / `UInt` / `UInt64` | `number` / `number` / `bigint` | `uint8_t` / `uint32_t` / `uint64_t` | `uint8_t` / `uint32_t` / `uint64_t` |
| `Float` / `Bool` | `number` / `boolean` | `double` / `bool` | `double` / `bool` |
| `String` | `string` | `const char *`（NUL 終端 UTF-8） | `char *`（`malloc`、ランタイムが解放） |
| `Bytes` | `Uint8Array` | `const uint8_t *data, size_t len` | `em_bytes`（`malloc`、ランタイムが解放） |
| `Array[A]` | `A` の JS `Array` | 未対応（E5204） | 未対応（E5204） |
| `()` | `undefined` | 省略 | `void` |
| `@external type` | ホストオブジェクト | `void *` | `void *` |
| コールバック（`fn(...) -> ...`） | JS 関数 | 未対応（E5201） | 未対応（E5201） |

境界での主な安全規則は次のとおりです。

- **所有権とコピー。** ホストから受け取った `Bytes` と `Array` は境界でコピーされるため、ホスト側の後続の書き換えが Emela のイミュータビリティを壊すことはありません。逆にホストへ渡した `Bytes` や `Array` をホスト側で書き換えてはなりません。C では `String` と `Bytes` のパラメータはランタイムが所有し、ホスト関数が戻るまで（`suspend fn` ではタスクが完了するまで）有効です。`U+0000` を含む `String` を C へ渡すと呼び出し前に欠陥になり、`String` や長さ 1 以上の `em_bytes` で `NULL` を返すと欠陥になります。
- **JS 境界での実行時チェック。** `Bytes` に `Uint8Array` 以外の値、`Array` に配列以外の値、符号なし整数に範囲外の値を返すと、境界で直ちに欠陥になります。
- **コールバックと `@borrowed`。** 外部関数のパラメータとして渡すコールバックは `Immediate` でなければなりません（`[type.effect-bound]`。そのため `Async` は不可、E4302）。`pure` でない外部関数では、コールバックの `R` に含められるのは `Io`・ホスト種別、およびその外部関数のモジュールの `External` だけです（E5003）。ホストがコールバックを保持してケイパビリティの `with` 終了後に呼ぶ恐れがあるため、既定ではケイパビリティも禁止されます。コールバックのパラメータに `@borrowed` を付けると「ホストはこの呼び出し中だけ保持する」という約束になり、ケイパビリティを含むコールバックを渡せます（外部関数の関数型パラメータ以外に書くと E5004）。

## 例外、失敗、非同期のホスト呼び出し

### ホストの例外は欠陥になる（`[ext.exception]`）

外部関数の宣言には `fails` 節を書けません。

- JS のホスト関数が投げた例外（`@external suspend fn` が返した Promise の reject や、ホストのタイマーコールバック内で後から投げられた未捕捉例外を含む）はすべて**欠陥**になります（第 5 章）。C には例外がないため、欠陥として報告したいホスト側の誤りは `suspend fn` で `em_complete_defect` を呼びます。C 側で `abort` やシグナルが発生すると欠陥ではなくプロセス終了になります。
- 回復可能なエラーとして扱いたい結果は境界型の値（ステータスコードや空文字列など）として返し、Emela のハンドラ内で `fail` に変換します。
- JS から受け取った孤立 UTF-16 サロゲートや C から受け取った不正な UTF-8 バイト列は、境界で置換文字 `U+FFFD` に正規化されます。
- Emela のコールバック内で発生した欠陥は、外部関数の例外で包み直されることなく元の欠陥のまま伝播します。

### 非同期のホスト呼び出し（`[ext.call]`、`[target.js.abort]`、`[ext.c-host]`）

`@external suspend fn` の呼び出しは、Emela ランタイムとホストの間の 3 つのやり取り――操作の開始、待機中ファイバが割り込まれた／大域枯渇した際のキャンセル通知、完了通知によるファイバの再開――で構成されます。

- **JS の場合（`[target.js.abort]`）：** ホスト関数は宣言された引数の後ろに追加の `AbortSignal` を 1 つ受け取り、`Promise`（または通常の値、即時解決扱い）を返します。待機が割り込まれるとランタイムがその `AbortSignal` をアボートします。

  ```js
  // src/timer.mjs
  export function sleepMs(ms, signal) {
    return new Promise((resolve) => {
      const id = setTimeout(() => resolve(undefined), ms);
      signal.addEventListener("abort", () => {
        clearTimeout(id);
        resolve(undefined);
      }, { once: true });
    });
  }
  ```

- **C の場合（`[ext.c-host]`）：** ホスト関数は末尾に `em_task *task` を受け取って `void` を返し、出力ディレクトリに生成される `"emela.h"` をインクルードします。

  ```c
  // src/timer.c
  #include "emela.h"

  static void on_done(em_task *task, void *ctx) {
    (void)ctx;
    em_complete_unit(task);
  }

  void host_sleep(int32_t ms, em_task *task) {
    em_on_cancel(task, on_done, NULL);
    em_after(ms, task, on_done, NULL);
  }
  ```

  - `emela.h` は戻り値型ごとの完了関数（`em_complete_int`、`em_complete_int64`、`em_complete_uint8`、`em_complete_uint`、`em_complete_uint64`、`em_complete_float`、`em_complete_bool`、`em_complete_string`、`em_complete_bytes`、`em_complete_unit`、`em_complete_handle`、および `em_complete_defect`）を提供します。
  - 完了関数は 1 つの `task` につき**ちょうど 1 回**呼びます。C 関数の中で即座に呼ぶことも（その場合ファイバは中断せず続行）、コールバックや別スレッドから後から呼ぶこともできます（完了関数はスレッドセーフですが、他の `em_*` 関数はランタイムのスレッドからのみ呼べます）。2 回目の完了や戻り値型と一致しない完了関数は欠陥になります。
  - `em_after`、`em_on_readable`、`em_on_writable` はネイティブランタイムのイベントループへ待機を登録し、`em_on_cancel` はキャンセル時のコールバックを登録します。キャンセル後でも、C 側はタスク領域を解放させるために完了関数を 1 回呼びます。

## `@export` とエントリアダプタ

### 関数をエクスポートする（`[ext.export]`）

Emela の関数をホストコードへ公開するには、エントリモジュールのトップレベル `fn` に `@export` を付けます。

```emel
@export(js, "add")
@export(c, "emela_add")
pub fn add(a: Int, b: Int) -> Int {
  a + b
}

@export(js, "default", "greet")
pub fn greet(name: String) -> String {
  "Hello, #{name}!"
}
```

- パラメータと戻り値は境界型でなければなりません（E5101）。
- `E` は空で、`R` に残せるのはホストエフェクト `Async` と `Io` のみです（E4301）。エクスポート関数はどの種別のホストから呼ばれるか分からないため、ホスト種別は与えられません。
- ホストからの 1 回の呼び出しが 1 つの独立した起動（launch）になります。JS では、中断し得るエクスポート関数は `Promise` を返し（欠陥時は reject）、中断しないエクスポート関数は値を直接返して欠陥時は例外を投げます（`[target.js.module]`、`[target.js.outcome]`）。ネイティブでは現時点で `Async` を含まない同期エクスポートのみ対応しており（E5202）、同一スレッド上で Emela コードが実行中にエクスポート関数を再入呼び出しすると欠陥になります（`[target.native.export]`）。

### エントリアダプタ（`[ext.entry]`、`[lib.http-service]`）

HTTP サーバーのように単純な境界値ではなく構造化されたプロトコルでホストとやり取りする場合は、*エントリアダプタ*を使います。エントリアダプタは第 1 パラメータに関数型を取る `@export` 関数（`Std.Http.serve` のようにどのモジュールに置いてもよい）です。第 1 パラメータは境界型である必要がなく、`ProcessHost` のようなホスト種別を要求することもできます。

アプリケーションはエントリモジュールで `@entry(...)` を付けて接続します。

```emel
import Std.Http
import Std.Http.Request
import Std.Http.Request.{Request}
import Std.Http.Response
import Std.Http.Response.{Response}
import Std.Platform.{Platform}

@entry(Http.serve)
pub fn app(request: Request) -> Response {
  with Platform() {
    Response.new(200, "path: #{Request.path(request)}")
  }
}
```

`app` は `Request` を受け取って `Response` を返す通常の Emela 関数のままなので、サーバーを起動せずにテストから直接 `app(req)` を呼べます。ビルド時には `@entry(Http.serve)` がアダプタの `@export` 名へ `app` を結びつけ、JS では `serve.mjs` を、WASM では `wasi:http/service@0.3.0` コンポーネントを生成します。

## `Rootstock`：標準ライブラリ内部の境界

標準ライブラリは次の 3 つの部分に分かれています（`[lib.layers]`、`[module.resolution]`）。

| 区分 | モジュール名 | 誰が使えるか |
|---|---|---|
| `core` | `Prelude`、`List`、`String`、数値型など | すべてのモジュール（`import` 不要） |
| `core`（同梱ソース専用） | `Rootstock` 以下（`Rootstock.Runtime` など） | 同梱の `core` と `std` のみ（`import` 経由） |
| `std` | `Std` 以下（`Std.Console`、`Std.Queue` など） | すべてのモジュール（`import` 経由） |

`Rootstock` 以下のモジュールには、`core` や `std` の土台となる内部的な `@intrinsic` 宣言や共通の並行ランタイムが置かれ、利用者のプログラムからは完全に隔離されています。

- 同梱ソース以外のプログラムにとって、`Rootstock` 以下のモジュールは存在しません。`import Rootstock.Runtime` はコンパイルエラー（E2004、注釈 `the modules under Rootstock are only for the standard library`）になります。
- プロジェクトのソースルート直下の `rootstock.emel`・`rootstock/` および依存ルート名 `Rootstock` は予約されています（E2002）。
- 利用者が使える `core` や `std` の `pub` 宣言のシグネチャに `Rootstock` の型を出してはなりません（`[lib.api-rules]`）。
- **言語仕様の一部ではない。** `Rootstock` の中身は未規定であり、どのリリースでも変更され得ます（`[lib.layers]`）。仕様が保証するのは `core` と `Std.*` を通じて観測できる振る舞いだけです。

第 18 章ではその裏側を覗き、現在のコンパイラと `Rootstock` ランタイムが 3 つのターゲットにわたって Emela を実際にどう実装しているかを見ていきます。

## まとめ

- `@external` は言語（`js`・`wasm`・`c`）ごとにホスト関数を宣言し、エントリから到達可能なものだけを検査します。`@external` を使う依存関係は `Pome.toml` の `[external]` で許可する必要があります。
- `pure fn` は副作用のないホスト関数を宣言して `R` に何も足しません。それ以外の `@external` 関数はモジュールの `External`（同じモジュールのハンドラだけが除去）と `Io`（エントリだけが提供）を足し、`suspend fn` なら `Async` も、さらに `uses` のホスト種別も足します。
- 境界を越えられるのは境界型（数値、`Bool`、`String`、`Bytes`、`Array`、`()`、`@external type`、コールバック）だけです。ホスト例外は欠陥になり、回復可能なエラーは値として返してハンドラ内で `fail` に変換します。
- 非同期ホスト呼び出し（`@external suspend fn`）は、JS では Promise と `AbortSignal`、C では `em_task *` と `emela.h` を通じて開始・キャンセル・完了の 3 段階をやり取りします。
- `@export` は境界型の関数を独立した起動として公開し、`Http.serve` のような `@entry` アダプタはホストプロトコルとテスト可能な通常の Emela 関数を橋渡しします。
- `Rootstock` は、標準ライブラリの内部プリミティブとランタイムを利用者コードから隠す同梱ソース専用・未規定の層です。

第 18 章では現在のコンパイラの内部構造――特殊化と単相化、ステートマシンとジェネレータ、Perceus 式の参照カウント、そして Emela 自身で書かれたターゲット非依存の共通ランタイム――を解説します。
