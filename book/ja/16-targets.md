# 16. 1 つのプログラム、3 つのターゲット

第 I 部と第 II 部では、プログラムがどこで実行されるかを意識せずに Emela を解説してきました。それが成り立つのは、仕様の柱の 1 つとして「同じプログラムはすべてのターゲットで同じ観測可能な結果を返さなければならない」と定められているからです（`[target]`）。JavaScript、WebAssembly、ネイティブのいずれに向けてビルドしても、整数は同じように折り返し、文字列は同じ文字数を数え、自己末尾再帰は一定のスタックで動き、タスクは同じ決定的な FIFO 順で切り替わります。

この章では、3 つのターゲットに共通して保証されること、仕様が実装定義として残していること、各ターゲットのビルドと実行の仕組み、ターゲットごとの枯渇の挙動、そして各ターゲットがまだサポートしていない機能を整理します（`[target]`、`[target.js]`、`[target.wasm]`、`[target.native]`）。

## 3 つのターゲットとティア

Emela は 3 つのターゲットに出力できます。`emela build`・`emela run`・`emela test` の `--target` オプション、または `Pome.toml` の `[build].target` で選びます。

| ターゲット | ティア | 出力形式 | サポート対象のホスト |
|---|---|---|---|
| `js` | Tier 1 | ES モジュール（`main.mjs`、`emela_runtime.mjs`、コピーされたホストファイル） | サーバー側 JS ホスト：Node 22 以降または Bun 1.4.3 以降（ブラウザは対象外） |
| `wasm` | Tier 1 | 単一の WASI 0.3 コンポーネント（`main.wasm`） | Wasmtime 49 以降（`-S p3=y`） |
| `native` | Tier 2 | 出力された C とそのマシンの C コンパイラで作るネイティブ実行ファイル（`main`） | macOS arm64 および glibc を持つ Linux x86_64（Windows は対象外） |

Tier 2 ターゲットも Tier 1 と同じ仕様に従い、同じテストスイートを通過します。違いは新機能の対応が Tier 1 より遅れる場合がある点だけです（`[target]`）。またネイティブターゲットはコンパイラを動かしているマシン向けの実行ファイルのみを生成し、クロスコンパイルは行いません（`[target.native]`）。

```emel
import Std.Console.{Console}
import Std.Platform.{Platform}

fn main() {
  with Platform() {
    console <- Console
    console.print_line("wrap: #{2147483647 + 1}")
    console.print_line("div: #{-7 / 2}, rem: #{-7 % 2}")
    console.print_line("round: #{Float.round(-2.5)}")
    console.print_line("len: #{String.length("👍")}, bytes: #{String.byte_size("👍")}")
  }
}
```

同じソースコードを 3 つのターゲットで実行すると、まったく同じ出力が得られます。

```console
$ emela run
wrap: -2147483648
div: -3, rem: -1
round: -3
len: 1, bytes: 4
$ emela run --target wasm
wrap: -2147483648
div: -3, rem: -1
round: -3
len: 1, bytes: 4
$ emela run --target native
wrap: -2147483648
div: -3, rem: -1
round: -3
len: 1, bytes: 4
```

## ターゲット間で同一と保証されること

JS の数値、WebAssembly の線形メモリ、C のマシン型の違いを超えて観測結果を一致させるため、仕様は基本操作の意味をホストから独立して定めています（`[target.number]`、`[target.string]`、`[target.tail-call]`）。

### 数値（`[target.number]`）

- **固定ビット幅と折り返し（ラップアラウンド）。** `Int` は符号付き 32 ビット、`Int64` は符号付き 64 ビット、`UInt8`・`UInt`・`UInt64` は符号なし 8・32・64 ビット整数です。`+`・`-`・`*`・単項 `-` のオーバーフローは符号付き型では 2 の補数で、符号なし型では 2ⁿ を法として折り返します。未定義動作にも欠陥にもなりません。`-2147483648 / -1` も `-2147483648` に折り返し（余りは `0`）、符号付き最小値に対する `abs` も最小値のまま折り返します。オーバーフローを検出したいときは `checked_add` や `checked_sub` を使います。
- **除算と剰余。** 整数除算は 0 方向に切り捨て、`%` の符号は被除数に従います（`-7 / 2 == -3`、`-7 % 2 == -1`）。いずれの整数型でも 0 による除算・剰余は欠陥になります。
- **浮動小数点数（`Float`）。** `Float` は IEEE 754 binary64 です。0 除算は IEEE の規定どおり `Infinity`・`-Infinity`・`NaN` になり、`%` は `fmod`（被除数の符号に従う）です。
- **明示的な型変換。** `Float.floor`・`ceil`・`round`（0.5 は 0 から遠い方向へ丸める：`2.5` → `3`、`-2.5` → `-3`）・`truncate` による `Float` から `Int` への変換では、結果が `Int` の範囲外になる場合や `NaN`・±`Infinity` の場合は欠陥になります（折り返しも飽和もしません）。`Int64.to_int` は下位 32 ビットへ折り返します。
- **`compare`・`min`・`max` の全順序。** `Float.compare`・`Float.min`・`Float.max` は演算子 `<` とは異なる全順序で比較します。`NaN` を最大の値とみなし、2 つの `NaN` は `Equal`、`0.0` と `-0.0` も `Equal` です。等しいときは第 1 引数を返し、一方だけが `NaN` のときは `Float.min(NaN, 1.0)` が `1.0`、`Float.max(NaN, 1.0)` が `NaN` を返します。

### 文字列（`[target.string]`）

- **Unicode スカラ値の列。** `String` は Unicode スカラ値（サロゲートを除く符号点）の列であり、孤立サロゲートや不正な UTF-8 列を含みません。内部エンコーディングは観測できず、ホストから渡された文字列は境界で正規化されます（第 17 章）。
- **書記素クラスタと符号点。** `String.length`・`String.chars`・`String.split(s, "")` は見た目の文字数（書記素クラスタ）単位で動作します（`String.length("👍")` は `1`）。一方、`String.contains`・`starts_with`・`ends_with`・空でない区切り文字での `split`・`Ord` による辞書順比較は符号点列として動作します。`String.byte_size` は常に UTF-8 表現のバイト数を返します（`"👍"` なら `4`）。`String.from_code_point(n)` は `0..=0x10FFFF` の範囲外やサロゲートに対して `None` を返します。
- **固定された空白文字表。** `String.trim` が取り除くのは Unicode `White_Space` プロパティを持つ固定の 25 文字です（U+FEFF と U+200B は含みません）。
- *Unicode バージョンに関する補足：* 書記素クラスタの境界はターゲット間で一致させるため固定の Unicode バージョンを使う方針ですが、どのバージョンに固定するかは未決です（`[target.string]`、`[open.list]` #18）。現在の JS ターゲットではホストの `Intl.Segmenter` を使用しています（`[target.js.string]`）。

### 末尾呼び出し、スケジューリング、エラー

- **自己末尾呼び出し（`[target.tail-call]`）。** すべてのターゲットで、関数自身への末尾呼び出しはスタックを消費しません（第 4 章）。それ以外の再帰の深さ上限は実装定義です。
- **終了コードと失敗の表示（`[dyn.error]`、`[error.defect]`）。** `main` に到達した未処理エラーは標準エラーに `error: <値>` を出力して終了コード `1`、欠陥は `defect: <メッセージ>` を出力して終了コード `101` で終了します。`main` が `ExitCode` を返した場合はその終了コードで終了します。
- **協調 FIFO スケジューリングと局所枯渇（`[task.basic]`、`[dyn.suspend]`）。** タスクの実行順、中断点での割り込み、確定的な `release` によるアンワインド、局所的な `deadlock` 検出は 3 つのターゲットすべてで同じ規則に従います。

## 実装定義として残されていること

各ターゲットに最も適した内部表現を選べるよう、仕様は次の事項を意図的に未規定（実装定義）としています（`[target.unspecified]`、`[dyn.memory]`）。

- 値のメモリ表現と、いつメモリが解放されるか（Emela にはメモリ解放に紐づくデストラクタはなく、後片付けは常にハンドラの `release` に書きます。第 11 章）。
- トレイトの実装方式（辞書渡しにするか、型ごとの複製にするか）。
- 必要なメモリを確保できなかったときの結果（欠陥になるか、`release` が走るか、`Exit.attempt` で `Die` として観測できるか、出力内容、終了コードを含む）。

プログラムはこれらのいずれにも依存してはなりません。

## 各ターゲットのビルドと実行

### JS ターゲット（`[target.js]`）

`emela build` と `emela run`（既定の `--target js`）は `target/emela/js/` 以下に ES モジュールを出力します（`[target.js.module]`）。

- `main.mjs`：エントリモジュール。ホストに向けてエクスポートされるのは `@export(js, ...)` が付いた関数と `@entry` アダプタだけです（`pub` は Emela モジュール間の可視性のみを制御します）。JS ホストのエントリスクリプトとして直接起動されたときだけ `main` を実行し、別モジュールから `import` されたときは実行しません。
- `emela_runtime.mjs`：JS ランタイム。`main.mjs` は使用する名前だけをここからインポートします。
- `emela_core/`、`emela_project/`、`emela_tests/`、`emela_pomes/<名前>@<バージョン>/`：`@external(js, "./...", ...)` が参照する `.emel` 以外のホストファイル群。出力ディレクトリごと別の場所へ移してもそのまま動きます。
- `serve.mjs`：HTTP サービス（`@entry(Http.serve)`）のときだけ出力され、`node:http` で受けたリクエストを `main.mjs` のデフォルトエクスポートの `fetch` へ渡します。

並行実行にはホストのイベントループを使います（`[target.js.event-loop]`、`[target.js.abort]`）。

- `@external(js, ...)` の `suspend fn` には、宣言された引数の末尾に追加の `AbortSignal` が渡されます。待機中のファイバが割り込まれたとき、大域枯渇になったとき、または起動全体が終了したときにランタイムがこのシグナルをアボートします。
- タスク切り替えの際、ランタイムは定期的にホストのイベントループへ制御を返し（`setImmediate`、なければ遅延 0 の `setTimeout`）、届いている完了通知が飢餓状態にならないようにします。
- ホストの `beforeExit` 通知が「イベントループが空になった」合図となり、`TestClock` の最も早い待機者の起床と大域枯渇の検出の両方に使われます（`[target.js.host]`）。

### WASM ターゲット（`[target.wasm]`）

`emela build --target wasm` は外部ツールチェーンを一切使わず、単一の自己完結した WASI 0.3 コンポーネント `target/emela/wasm/main.wasm` を出力します（`[target.wasm.output]`）。

- ランタイム（および `SystemTcp.upgrade_tls` に到達するときは同梱の TLS 実装と Mozilla ルート証明書群）がそのまま `main.wasm` に組み込まれます。
- 通常のプログラムは `wasi:cli/run@0.3.0` をエクスポートし、HTTP サービス（`@entry(Http.serve)`）は `wasi:http/service@0.3.0` ワールドの `wasi:http/handler@0.3.0` をエクスポートします。
- インポートは必要最小限に絞られます。常にインポートするのは `wasi:cli/stdout`・`stderr`・`exit`（`@0.3.0`）だけで、環境変数・乱数・システムクロック・ソケット・HTTP の各インターフェースは到達可能なコードが実際に使うときだけインポートされます。
- `emela run --target wasm` は `wasmtime run -S p3=y main.wasm`（HTTP サービスでは `wasmtime serve -S p3=y,cli=y main.wasm`）を起動し、コンポーネントがソケットをインポートするときだけ `-S inherit-network=y,allow-ip-name-lookup=y` を追加します（`[target.wasm.run]`）。使用する Wasmtime 49 以降のバイナリは環境変数 `EMELA_WASMTIME` で指定できます。

### ネイティブターゲット（`[target.native]`）

`emela build --target native` は C11 + POSIX.1-2008 のソースコードを出力し、そのマシンの C コンパイラを 1 回呼び出して `target/emela/native/main` と `emela.h` を生成します（`[target.native.output]`、`[target.native.cc]`）。

- **C コンパイラとフラグの指定。** 既定では `PATH` 上の `cc` を呼び出します。環境変数 `EMELA_CC` で別のコンパイラを指定できます（GCC と Clang に対応。`EMELA_CC` は単一の実行ファイル名として扱われ、空白では分割されません）。追加のフラグは `EMELA_CC_ARGS` に空白区切りで渡します。コマンドライン末尾（全ソースファイルの後）に付加されるため、`-O2` による上書きや `-l<ライブラリ>` のリンクに使えます。
- **`EMELA_CC_ARGS` の注意点。** 末尾に付加されたフラグはそれ以前のフラグより優先されます。算術や浮動小数点の丸め（融合積和の許可など）、あるいはリンクの振る舞いを変えるフラグを渡すと、他ターゲットと異なる結果になったり異常終了したりすることがあり、そのような実行ファイルには `[target]` の同一性保証は適用されません（`[target.native.cc]`）。
- **イベントループと OS の扱い。** 非同期のホスト呼び出しはランタイム自身のイベントループで処理され（`[target.native.event-loop]`）、登録されたタイマー（`em_after`）、ファイル記述子（`em_on_readable`・`em_on_writable`）、他スレッドからの完了通知を待ち受けます。実行ファイルは `SIGPIPE` を無視し、閉じられた標準出力への書き込みはきれいにアンワインドして終了コード `141` で終了、閉じられた標準エラーへの書き込みは破棄して続行します（`[target.native.run]`）。
- **リーク検査。** ネイティブランタイムは参照カウントでメモリを管理しているため、環境変数 `EMELA_LEAK_CHECK` に空でない値を設定すると終了時に未解放の確保領域が残っていないか検査します。残っていれば標準エラーに `emela: leak check: <件数> allocations are still live` を出力して終了コード `99` で終了します（`[target.native.run]`）。

## 各ターゲットでの枯渇

第 13 章では 2 種類の枯渇を区別しました（`[dyn.suspend]`）。

- **局所枯渇（`deadlock`）** は、`with` の内側の全ファイバがその `with` 以内で作られた対象だけを待っている状態を Emela のスケジューラ内部で検出します。JS・WASM・ネイティブのすべてで同じように動作します。
- **大域枯渇（``the host will not complete `f` ``）** は、ホストから「これ以上完了は届かない」という通知を受け取れるかどうかに依存します。
  - **JS：** ホストの `beforeExit` イベントによって検出します（`[target.js.host]`）。
  - **ネイティブ：** 実行可能なファイバがなく、登録済みタイマーもファイル記述子も他スレッドからの未配信完了もないことをランタイムのイベントループが検出します（`[target.native.event-loop]`）。
  - **WASM：** **検出されません**（`[target.wasm.run]`）。WASI 0.3 にはこれ以上完了が届かないことを伝える仕組みがないため（`waitable-set.wait` がそのまま待ち続けます）、大域的に停滞したコンポーネントは待機し続けます。（なお現時点ではユーザー定義の `@external(wasm, ...)` が未対応のため、完了を返さずに落とす外部関数を WASM 上で書くことはできません。）

いずれのターゲットでも、`TestClock` の待機があるときは大域枯渇の判定より先に仮想時刻を進めます。

## 各ターゲットでまだサポートされていない機能

ターゲット固有の対応状況は、エントリポイント（`main`、テスト、またはライブラリの公開関数）から*到達可能*なコードだけに対して検査されます（`[ext.decl]`）。そのため、WASM やネイティブのビルドでも、`Http.send` のような未対応の操作を実際に呼ばない限り `with Platform()` と書いてビルドできます。

| 機能 | `js` | `wasm` | `native` |
|---|---|---|---|
| 言語本体、`Tasks`、`Queue`、`Semaphore`、`Generator` | 対応 | 対応 | 対応 |
| `SystemConsole`、`SystemStdout`、`SystemStderr`、`SystemArgs`、`SystemEnv`、`SystemRandom`、`SystemClock.now` | 対応 | 対応 | 対応 |
| `SystemClock.sleep` | 対応 | 未対応 | 対応 |
| `SystemStdin`、`Std.FileSystem` | 対応 | 未対応 | 対応 |
| `SystemTcp`（`connect`・`read`・`write`・`close`） | 対応 | 対応 | 対応 |
| `SystemTcp.upgrade_tls` | 対応 | 対応（同梱 TLS） | 未対応 |
| `SystemHttp`（HTTP クライアント） | 対応 | 未対応 | 未対応 |
| `@entry(Http.serve)`（HTTP サービス） | 対応（`serve.mjs`） | 対応（`wasi:http/service@0.3.0`） | 未対応（E5203） |
| ユーザー定義の `@external` 関数 | 対応 | 未対応（ユーザー WIT 未対応） | 対応（`@external(c, ...)`。コールバック E5201・`Array` E5204 は未対応） |
| ユーザー定義の `@export` 関数 | 対応（同期・`Async`） | 未対応（同梱エントリアダプタのみ） | 対応（同期のみ。`Async` E5202・コールバック・`Array` E5204 は未対応） |

## まとめ

- Emela は `js`（Tier 1）、`wasm`（Tier 1・WASI 0.3 コンポーネント）、`native`（Tier 2・C11 + POSIX.1-2008 経由の実行ファイル）の 3 ターゲットを持ち、数値・文字列・自己末尾呼び出し・エラー・スケジューリング・局所枯渇の観測可能な意味を一致させています。
- メモリ表現、値の解放タイミング、トレイトのコンパイル方式、メモリ不足時の挙動は実装定義です。
- 各ターゲットはホスト本来の流儀で接続されます（JS は ES モジュールと `AbortSignal`、WASM は単一の WASI 0.3 コンポーネント、ネイティブは独自イベントループと `EMELA_CC`・`EMELA_CC_ARGS`・`EMELA_LEAK_CHECK`）。
- 局所 `deadlock` 検出は全ターゲット共通で、大域枯渇の検出は JS とネイティブで機能し WASM では行われません。
- 到達性に基づく検査により、一部のプラットフォームハンドラが未対応のターゲットでも `Platform()`・`Process()` やターゲット共通モジュールをそのまま共有できます。

第 17 章では、ホストとの境界そのもの――`@external`、`pure fn`、ホスト型と境界型、`Io` と `External`、`@export`、エントリアダプタ、そして `Rootstock` 層――を詳しく見ていきます。
