**ダウンロード、インストール、初期設定、AGENTS.md連携、ログの保存と再確認までを詳しく解説**

Codexでプログラムの作成や修正を進めていると、ファイルの検索や動作確認などのコマンドが実行され、大量のログが取り込まれることがあります。このような必要としないログまで取り込まれると、多くのトークンが消費されてしまいます。

この「大量ログによるトークンの無駄遣い」を減らすために活用したいのが、コマンド出力管理ツール「h5i」です。長くなりがちなコマンド出力を保存し、Codexには要約や必要な情報だけを返すことで、ログによるトークン消費を抑えます。

h5iが特に力を発揮するのは、プログラムの作成や修正に伴って発生する長いコマンド出力です。大量のログによる無駄なトークン消費をピンポイントで抑え、Codexをより効率よく活用できます。

本記事では、h5iで抑えられるトークン消費の範囲をはじめ、Windows x64版のダウンロードと安全確認、PowerShellを使ったインストール、AGENTS.mdによるCodexとの連携、長いコマンド出力の保存・確認方法まで、初心者でも迷わず操作できるように、実際の手順に沿って詳しく解説します。

更新、アンインストール、トラブル発生時の対処方法もまとめた、導入後も繰り返し確認できる保存版マニュアルです。


**この記事で分かること**

* h5iで抑えられるトークン消費の範囲
* Windows版h5iのダウンロードと安全確認
* PowerShellを使ったインストール方法
* Codexと`AGENTS.md`を連携させる方法
* 長いコマンド出力を保存して必要な情報だけ確認する方法
* 更新、アンインストール、トラブル発生時の対処方法

## 結論：長いコマンド出力はh5iに保存し、Codexには要点だけを返す

Windows版ChatGPTデスクトップアプリでCodexを使っていると、テスト、ビルド、リンター、検索、`git diff`などから大量の出力が返ることがあります。

そのままCodexに読ませると、必要なエラー数行だけでなく、大量の成功ログや進捗表示まで作業コンテキストへ入ります。

h5iの`capture run`を使うと、長い出力の全文をプロジェクト内のh5i保存領域へ残し、Codexには短く整理した結果だけを返せます。

通常の実行例は次のとおりです。

```powershell
npm test
```

h5iを使う場合は、次のように実行します。

```powershell
h5i capture run -- npm test
```

h5iは、長い出力の元データを保存したうえで、終了コードと要点を短く返します。

対応しているテストランナーやリンターなどでは、失敗件数、主なエラー、該当ファイルなども構造化されます。対応していないコマンドでは、取得できる範囲の汎用的な結果が返ります。

詳しいログが必要になった場合だけ、保存された出力を読み直します。

```powershell
h5i recall object ID
```

ただし、h5iをWindowsへインストールしただけでは、Codexのトークン消費を効率的に減らせません。

トークン消費を抑えるには、`AGENTS.md`へ、長い出力が予想されるコマンドを`h5i capture run`経由で実行するルールを追加します。

今回は、Codex CLIやWSLを使わず、Windows版ChatGPTデスクトップアプリとPowerShellで進めます。h5iの適用には、`AGENTS.md`方式と手動の`h5i capture run`を使用します。

## h5iを導入する前に知っておきたいこと

**重要：h5iが減らすのは主にツール出力のコンテキスト量**

h5iは、ChatGPTやCodexのすべてのトークン消費を自動的に減らすものではありません。

主に減らせるのは、Codexがシェルコマンドの長い出力を読むために使うコンテキストです。

対象になりやすいものは次のとおりです。

* テスト結果
* ビルドログ
* コンパイルエラー
* リンターや型チェックの結果
* 大量の検索結果
* 大きなJSON
* 長い`git diff`
* 再帰的なファイル一覧
* デバッグログ

一方、次の内容がすべて減るわけではありません。

* 利用者が入力した依頼文
* Codexが作成する回答
* Codexが読むソースコード
* 会話へ直接貼り付けた長文
* 画像、PDF、Webページなどの解析
* h5iで保存した元ログを後から全文表示した場合の読み取り量

また、h5iが減らすのはエージェントのコンテキストへ入るツール出力です。

ChatGPTの契約プラン上の利用回数、画面に表示される残量、API課金額などが、同じ割合で必ず減ると保証するものではありません。

**公式ベンチマークの「約95％削減」は常に出る数値ではない**

h5i公式ベンチマークでは、`pytest`、`cargo test`、`tsc`、`go build`、ノイズの多いサービスログ、大規模JSONの6種類の出力を合計し、エージェントのコンテキストへ入るトークン数が27,942から1,176へ減少しました。削減率は95.8％です。

ただし、これはベンチマーク対象となった6種類の出力を合計した結果です。Codex全体のトークン消費が95.8％減るという意味ではなく、すべての環境やコマンドで同じ削減率になるわけでもありません。

成功行が大量に並ぶテストログは大きく減らせますが、すべての行が重要な診断結果であるリンター出力などは、削減率が低くなる場合があります。

正確には、**長い出力のうち不要な部分をコンテキストへ入れず、必要な情報と元ログの両方をシステムに残せる仕組み**です。

**この記事で使用する名称**

OpenAIの正式な製品名は「ChatGPTデスクトップアプリ」です。

この記事では、Windows版ChatGPTデスクトップアプリ内でCodexを使用する環境を、読みやすくするために「Codexデスクトップ」と表記します。

対象は次の環境です。

* Windows版ChatGPTデスクトップアプリ
* Windowsネイティブ環境で動作するCodex
* Windows x64版h5i
* PowerShell
* Gitで管理されたローカルプロジェクト

Codex CLI、VS Code拡張機能、WSL内へLinux版h5iを導入する手順は対象外です。

**Codex本体の実行環境と統合ターミナルは別の設定**

Windows版ChatGPTデスクトップアプリでは、WindowsネイティブのCodexエージェントはPowerShellを使ってコマンドを実行します。

一方、アプリの統合ターミナルには、利用者が操作するターミナルとして、PowerShell、コマンドプロンプト、Git Bash、WSLなどを選択できます。

この2つは同じ意味ではありません。

* Codex本体の実行環境：エージェントが作業中に使うシェル環境
* 統合ターミナル：利用者がチャット内で開いて操作するターミナル

この記事では、説明とコマンドを統一するため、統合ターミナルもPowerShellに設定します。

**コマンドを入力する場所**

この記事には、PowerShellで実行するコマンドと、Codexへ渡す依頼文（プロンプト）が含まれます。

入力場所を間違えないように、次の3種類に分けて表記します。

**Windows側のPowerShellで実行**

WindowsのスタートメニューまたはWindows Terminalから開いたPowerShellへ入力します。

主に次の作業で使用します。

* h5iのダウンロード後の確認
* SHA-256の照合
* `h5i.exe`の配置
* Pathの設定後の動作確認
* h5i本体の更新や削除

**Codexの統合ターミナル（PowerShell）で実行**

Codexデスクトップ内で対象プロジェクトを開き、右上のターミナルアイコンから開いた統合ターミナルへ入力します。

この記事では、統合ターミナルをPowerShellに設定したものとします。
つまり、こちらのCodexデスクトップの統合ターミナルは、PowerShellで開くということです。

主に次の作業で使用します。

* Gitリポジトリの確認
* `h5i init`
* `h5i objects setup`
* `h5i capture run`
* `h5i recall objects`

**Codexの入力欄へ貼り付ける**

ChatGPTデスクトップアプリ内のCodex入力欄へ、作業の依頼文として貼り付けます。

PowerShellコマンドではありません。

```text
このプロジェクトのAGENTS.mdを確認してください。
```

**PowerShell用コマンドを入力しない場所**

この記事でPowerShell用として掲載しているコマンドは、次の場所へそのまま入力しないでください。

* コマンドプロンプト
* Git Bash
* WSLのLinuxターミナル
* Codexの入力欄

この記事では、PowerShell固有の変数、コマンドレット、引用符、改行記号を使用しています。

WSLでh5iを使う場合は、Windows版`h5i.exe`ではなく、WSL側へLinux版h5iを導入してください。

**この記事の検証時点とh5iのバージョン**

この記事は、2026年7月31日時点の次の公式情報を基にしています。

* h5i公式GitHubリリース
* h5i公式マニュアル
* h5i公式トークン削減記事
* OpenAI公式のWindows版ChatGPTデスクトップアプリ説明
* OpenAI公式の統合ターミナル説明
* OpenAI公式の`AGENTS.md`説明

2026年7月31日時点で、h5iの最新正式版は`v0.3.0`です。

Windows x64向けには、次のZIPファイルが配布されています。

```text
h5i-v0.3.0-x86_64-pc-windows-msvc.zip
```

同じリリースにはSHA-256確認用ファイルもあります。

```text
h5i-v0.3.0-x86_64-pc-windows-msvc.zip.sha256
```

h5i v0.3.0の公式配布対象には、Windows ARM64版は含まれていません。

この記事はWindows x64を対象にします。

## h5iとは

h5iは、AIコーディングエージェントの作業をGitリポジトリ内で記録、確認、共有するためのオープンソースツールです。

主な機能には次のものがあります。

* 長いコマンド出力の保存と要約
* コマンドの終了コードや構造化結果の記録
* AIが行った変更の由来や作業履歴の記録
* セッションをまたいだ作業コンテキストの保存
* 保存した出力の検索と再確認
* 複数エージェント間の作業共有
* 分離された作業環境や監査機能

この記事では、そのうち「長いコマンド出力をコンテキスト外へ保存する機能」を中心に使用します。

**h5iが保存するもの**

`h5i capture run`の出力が保存対象になった場合、概ね次の2種類が作られます。

* 元の長い出力：`.git/.h5i/objects/`配下のローカル保存領域
* 出力を指す情報と短い結果：`refs/h5i/objects`のGit参照

Git参照とは、Git内部で履歴や保存情報を指し示す仕組みです。通常のプロジェクトフォルダーとして表示される場所ではありません。

通常の`git push`だけでは、`.git/.h5i/`や`refs/h5i/*`にあるh5iのデータは自動的に共有されません。

マニフェストや要約を共有する場合は`h5i share push`、元ログを共有する場合は`h5i objects push`など、h5i専用の共有操作が必要です。特に元ログの大きなデータは、標準ではローカルに残ります。

この記事では単独のWindows環境で使う基本操作を扱うため、共有機能は必須としません。

## 導入前に確認するもの

次の環境を準備してください。

* Windows x64
* Windows版ChatGPTデスクトップアプリ
* PowerShell
* Git
* ローカルの作業フォルダー
* その作業フォルダーをGitリポジトリとして管理できる状態

GitHubアカウントやGitHub上のリモートリポジトリは必須ではありません。

ローカルのGitリポジトリだけでもh5iを使用できます。

**導入の流れ**

この記事では、次の順番で設定します。

1. Windowsがx64か確認する
2. h5iを公式GitHubからダウンロードする
3. SHA-256を確認する
4. `h5i.exe`を配置する
5. ユーザー環境変数のPathへ追加する
6. PowerShellとChatGPTデスクトップアプリを開き直す
7. h5i本体の動作を確認する
8. 統合ターミナルをPowerShellに設定する
9. Codexで対象プロジェクトを開く
10. Gitリポジトリを確認する
11. `h5i init`を実行する
12. `h5i init`による変更を確認する
13. `AGENTS.md`にh5iルールがあるか確認する
14. h5iルールがない場合だけ`h5i objects setup`を実行する
15. 新しいチャットで`AGENTS.md`を読み込ませる
16. Codexがh5i経由で実行したコマンドを確認する
17. h5iの保存と再確認を試す

## h5iをWindowsへインストールする

### 1. Windowsがx64か確認する

**画面から確認する方法**

1. Windowsの「設定」を開きます。
2. 「システム」を開きます。
3. 「バージョン情報」を開きます。
4. 「システムの種類」を確認します。

次のように表示されていれば、この記事の対象です。

**表示例**

```text
64 ビット オペレーティング システム、x64 ベース プロセッサ
```

**PowerShellから確認する方法**

**Windows側のPowerShellで実行**

```powershell
$architecture = (
    Get-CimInstance Win32_Processor |
    Select-Object -First 1
).Architecture

switch ($architecture) {
    9  { 'x64' }
    12 { 'ARM64' }
    0  { 'x86' }
    default { "その他のアーキテクチャ: $architecture" }
}
```

**表示例**

```text
x64
```

`x64`と表示された場合は、この記事の対象です。

`ARM64`、`x86`、または「その他のアーキテクチャ」と表示された場合は、この記事で案内するWindows x64版h5iを使用しないでください。

`Win32_OperatingSystem`の`OSArchitecture`は、32ビットOSか64ビットOSかを確認する情報です。x64とARM64を確実に区別する目的では使用しません。

### 2. h5iを公式GitHubからダウンロードする

2026年7月31日時点、最新版のh5i v0.3.0と、Windows版ChatGPTデスクトップアプリ内のCodexを対象にしています。

h5iは、公式GitHubのリリースページからダウンロードします。

[h5i公式リリースページ](https://github.com/h5i-dev/h5i/releases/latest)

「Assets」を開き、次の2つをダウンロードします。

```text
h5i-v0.3.0-x86_64-pc-windows-msvc.zip
h5i-v0.3.0-x86_64-pc-windows-msvc.zip.sha256
```

ZIPファイルだけでなく、同じリリースの`.sha256`ファイルも保存してください。

### 3. ZIPファイルのSHA-256を確認する

ダウンロードしたZIPを展開する前に、SHA-256を照合します。

ZIPファイルと`.sha256`ファイルがWindowsの「ダウンロード」フォルダーにある状態で、次を実行します。

コード内の`{374DE290-123F-4565-9164-39C4925E467B}`は、Windowsが「ダウンロード」フォルダーを識別するための共通IDです。個人ごとに変わるIDではありません。

このIDから実際の保存先を取得するため、ダウンロードフォルダーを別のドライブなどへ移動している場合にも対応できます。

**Windows側のPowerShellで実行**

```powershell
$version = '0.3.0'
$fileName = "h5i-v$version-x86_64-pc-windows-msvc.zip"

$downloadsKey = `
    'HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\User Shell Folders'

$downloads = (
    Get-ItemProperty -LiteralPath $downloadsKey
).'{374DE290-123F-4565-9164-39C4925E467B}'

if ([string]::IsNullOrWhiteSpace($downloads)) {
    throw 'Windowsのダウンロードフォルダーを取得できません。'
}

$downloads = [Environment]::ExpandEnvironmentVariables($downloads)

$archive = Join-Path $downloads $fileName
$checksumFile = "$archive.sha256"

if (-not (Test-Path -LiteralPath $archive)) {
    throw "ZIPファイルが見つかりません: $archive"
}

if (-not (Test-Path -LiteralPath $checksumFile)) {
    throw "SHA-256ファイルが見つかりません: $checksumFile"
}

$expected = (
    (Get-Content -LiteralPath $checksumFile -Raw).Trim() -split '\s+'
)[0].ToLowerInvariant()

$actual = (
    Get-FileHash -LiteralPath $archive -Algorithm SHA256
).Hash.ToLowerInvariant()

if ($actual -ne $expected) {
    throw 'SHA-256が一致しません。ZIPファイルを使用しないでください。'
}

Write-Host "SHA-256が一致しました: $actual"
```

**表示例**

```text
SHA-256が一致しました: 長い英数字
```

一致しない場合は、ZIPファイルを展開しないでください。

公式リリースページから2つのファイルを再ダウンロードし、もう一度確認します。

### 4. h5i.exeを配置する

この記事では、ユーザー単位で管理しやすい次の場所へ配置します。

```text
%LOCALAPPDATA%\Programs\h5i
```

通常は次のようなパスになります。

```text
C:\Users\ユーザー名\AppData\Local\Programs\h5i
```

**画面操作で配置する方法**

1. ダウンロードしたZIPファイルを右クリックします。
2. 「すべて展開」を選びます。
3. 展開したフォルダー内の`h5i.exe`を確認します。
4. エクスプローラーのアドレス欄へ`%LOCALAPPDATA%\Programs`と入力します。
5. `h5i`フォルダーを作ります。
6. `h5i.exe`を作成したフォルダーへコピーします。

最終的な配置場所は次のとおりです。

```text
%LOCALAPPDATA%\Programs\h5i\h5i.exe
```

**PowerShellで配置する方法**

画面操作の代わりにPowerShellで展開、配置する場合は次を実行します。

**Windows側のPowerShellで実行**

```powershell
$version = '0.3.0'
$fileName = "h5i-v$version-x86_64-pc-windows-msvc.zip"

$downloadsKey = `
    'HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\User Shell Folders'

$downloads = (
    Get-ItemProperty -LiteralPath $downloadsKey
).'{374DE290-123F-4565-9164-39C4925E467B}'

if ([string]::IsNullOrWhiteSpace($downloads)) {
    throw 'Windowsのダウンロードフォルダーを取得できません。'
}

$downloads = [Environment]::ExpandEnvironmentVariables($downloads)

$archive = Join-Path $downloads $fileName
$extractDir = Join-Path `
    $env:TEMP `
    ("h5i-v$version-" + [guid]::NewGuid().ToString('N'))
$installDir = Join-Path $env:LOCALAPPDATA 'Programs\h5i'

if (-not (Test-Path -LiteralPath $archive)) {
    throw "ZIPファイルが見つかりません: $archive"
}

New-Item `
    -ItemType Directory `
    -Path $extractDir `
    -Force | Out-Null

New-Item `
    -ItemType Directory `
    -Path $installDir `
    -Force | Out-Null

Expand-Archive `
    -LiteralPath $archive `
    -DestinationPath $extractDir `
    -Force

$executable = Get-ChildItem `
    -LiteralPath $extractDir `
    -Filter 'h5i.exe' `
    -File `
    -Recurse |
    Select-Object -First 1

if (-not $executable) {
    throw '展開先にh5i.exeが見つかりません。'
}

Copy-Item `
    -LiteralPath $executable.FullName `
    -Destination (Join-Path $installDir 'h5i.exe') `
    -Force

Write-Host "h5i.exeを配置しました: $installDir"

Remove-Item `
    -LiteralPath $extractDir `
    -Recurse `
    -Force `
    -ErrorAction SilentlyContinue
```

公式リリースの完成済み`h5i.exe`を使用する場合、Rustを別途インストールする必要はありません。

**Windowsに実行を止められた場合**

公式GitHubからダウンロードし、SHA-256が一致したファイルであることを確認したうえで、ブロック情報を解除できます。

**Windows側のPowerShellで実行**

```powershell
$h5iExe = Join-Path `
    $env:LOCALAPPDATA `
    'Programs\h5i\h5i.exe'

Unblock-File -LiteralPath $h5iExe
```

出所を確認できない`h5i.exe`に対して実行しないでください。

### 5. ユーザー環境変数のPathへ追加する

`h5i.exe`が入っているフォルダーを、ユーザー環境変数のPathへ追加します。

登録するのは`h5i.exe`そのものではなく、次のフォルダーです。

```text
%LOCALAPPDATA%\Programs\h5i
```

**画面から設定する方法**

1. Windowsのスタートメニューを開きます。
2. 「環境変数」と検索します。
3. 「環境変数を編集」を開きます。
4. 「環境変数」を押します。
5. 上側の「ユーザー環境変数」にある「Path」を選びます。
6. 「編集」を押します。
7. 「新規」を押します。
8. `%LOCALAPPDATA%\Programs\h5i`を追加します。
9. 同じパスが重複していないことを確認します。
10. 「OK」を押して閉じます。

システム環境変数ではなく、ユーザー環境変数のPathへ追加します。

### 6. PowerShellとChatGPTデスクトップアプリを開き直す

Pathを変更した後は、変更前から開いていたアプリを終了します。

* PowerShell
* Windows Terminal
* VS CodeなどのIDE
* ChatGPTデスクトップアプリ
* 開いている統合ターミナル

ChatGPTデスクトップアプリは、ウィンドウを閉じてもバックグラウンドに残る場合があります。

タスクトレイやタスクマネージャーを確認し、必要に応じて完全に終了してから起動し直してください。

### 7. Windows側のPowerShellで動作を確認する

新しくPowerShellを開き、次を実行します。

**Windows側のPowerShellで実行**

```powershell
(Get-Command h5i).Source
h5i --version --json
```

`(Get-Command h5i).Source`では、次のようなパスが表示されます。

**表示例**

```text
C:\Users\ユーザー名\AppData\Local\Programs\h5i\h5i.exe
```

`h5i --version --json`では、バージョン`0.3.0`を確認します。

Path経由では見つからない場合、フルパスで直接確認します。

**Windows側のPowerShellで実行**

```powershell
$h5iExe = Join-Path `
    $env:LOCALAPPDATA `
    'Programs\h5i\h5i.exe'

& $h5iExe --version --json
```

フルパスでは実行できるのに`h5i --version --json`では見つからない場合、h5i本体ではなくPath設定を見直します。

## Codexでh5iを使う準備をする

### 8. 統合ターミナルをPowerShellに設定する

ChatGPTデスクトップアプリの設定を開き、統合ターミナルの既定値をPowerShellにします。

Windows版アプリでは、環境に応じて次のような候補が表示されます。

* PowerShell
* コマンドプロンプト
* Git Bash
* WSL

設定変更は、新しく開く統合ターミナルへ反映されます。

すでに統合ターミナルを開いている場合は、アプリを再起動するか、新しいチャットまたは新しいターミナルを開きます。

### 9. Codexで対象プロジェクトを開く

ChatGPTデスクトップアプリで、h5iを使用するローカルプロジェクトを開きます。

次の点を確認してください。

* Codexを使用している
* 正しいプロジェクトを開いている
* 統合ターミナルがPowerShellになっている

右上のターミナルアイコンから統合ターミナルを開きます。

公式説明では、次のショートカットでも開けます。

```text
Ctrl + `
```

日本語キーボードで押しにくい場合は、画面上のターミナルアイコンを使用してください。

現在位置を確認します。

**Codexの統合ターミナル（PowerShell）で実行**

```powershell
Get-Location
```

表示された場所が、h5iを設定するプロジェクトと一致していることを確認します。

### 10. Gitリポジトリを確認する

h5iはGitリポジトリ内で初期設定します。

**Codexの統合ターミナル（PowerShell）で実行**

```powershell
git rev-parse --show-toplevel
```

プロジェクトのルートパスが表示された場合は、すでにGitで管理されています。

`git init`を追加で実行する必要はありません。

Gitリポジトリではないというエラーが出た場合は、現在位置をもう一度確認します。

**Codexの統合ターミナル（PowerShell）で実行**

```powershell
Get-Location
```

新しく作った対象フォルダーをGitで管理する場合だけ、対象フォルダー内で次を実行します。

```powershell
git init
```

ユーザーフォルダー全体や、別のプロジェクトで誤って`git init`を実行しないでください。

## h5iをプロジェクトへ初期設定する

ここまでで、h5iをWindowsから実行し、対象のGitプロジェクトを開く準備ができました。

ただし、ここまでの作業だけではトークン消費は減りません。

Codexが実際にh5iを使うための設定は、ここからです。

ここから先では、次の作業を行います。

* h5iをプロジェクトへ初期設定する
* `AGENTS.md`のh5iルールを確認し、ない場合だけ追加する
* Codexが長い出力をh5i経由で処理するか確認する
* 保存されたログを必要なときだけ読み直す

### 11. h5iをプロジェクトへ初期設定する

正しいGitプロジェクトを開いていることを確認し、初期設定前の状態を確認します。

**Codexの統合ターミナル（PowerShell）で実行**

```powershell
git status --short
```

`git status --short`で何か表示された場合は、`h5i init`を実行せず、ここで作業を止めてください。そのまま初期設定すると、以前からあった変更とh5iによる変更を区別しにくくなります。

表示されたファイルが、保存していない作業や未確定の変更ではないか確認してから、初期設定へ進みます。

何も表示されなければ、h5i導入前の作業ツリーに変更はありません。

続いて、h5iを初期設定します。

```powershell
h5i init
```

`h5i init`は、現在のGitリポジトリに次のような設定を作ります。

* `.git/.h5i/`の保存領域
* Codex向け`AGENTS.md`
* 長い出力をh5iで扱うためのエージェント向け案内

h5i公式マニュアルでは、`h5i init`は各Gitリポジトリで最初に1回実行するコマンドとされています。

初期設定後、状態を確認します。

```powershell
h5i doctor --json
```

`h5i doctor`は、h5iの保存領域とGit参照の状態を確認します。

`--repair`を付けなければ、通常は診断だけを行います。

### 12. h5i initによる変更を確認する

`h5i init`実行後は、プロジェクトへ加えられた変更を確認します。

**Codexの統合ターミナル（PowerShell）で実行**

```powershell
git status --short
git diff --check
git diff

if (Test-Path -LiteralPath '.\AGENTS.md') {
    Get-Content -LiteralPath '.\AGENTS.md' -Raw
}
```

主に次の点を確認します。

* 既存の`AGENTS.md`が不自然に上書きされていないか
* 以前からあるプロジェクトルールが消えていないか
* 不要なファイルが追加されていないか
* 文字コードや改行が意図せず変わっていないか
* `git diff --check`でエラーが出ていないか

`.git/.h5i/`は`.git`内部に作られるため、通常の`git status`にはそのまま表示されません。

新しく作成された未追跡ファイルは、通常の`git diff`だけでは内容が表示されません。

そのため、`git status --short`で新規ファイルの有無を確認し、`AGENTS.md`は`Get-Content`でも内容を確認します。

内容が分からない変更を確認せずにコミットしないでください。

### 13. AGENTS.mdのh5iルールを確認する

Codexは、作業開始時に`AGENTS.md`を読み、プロジェクト固有の指示として使用します。

h5iのバージョンによって文章や見出しは変わる可能性があるため、特定の見出し名ではなく、h5i関連の記述があるか確認します。

**Codexの統合ターミナル（PowerShell）で実行**

```powershell
if (Test-Path -LiteralPath '.\AGENTS.md') {
    Select-String `
        -Path '.\AGENTS.md' `
        -Pattern 'h5i capture run|h5i recall object'
} else {
    Write-Warning 'AGENTS.mdが見つかりません。'
}
```

`h5i capture run`などの記述が表示されれば、エージェント向けのh5i案内が追加されています。

### 14. h5iのルールが見つからない場合

`AGENTS.md`にトークン削減用の案内が見つからない場合は、次を実行します。

**Codexの統合ターミナル（PowerShell）で実行**

```powershell
h5i objects setup
```

`h5i objects setup`は、長い出力をh5iで処理するための案内を、`AGENTS.md`などのエージェント向け指示ファイルへ追加します。

公式マニュアルでは、この処理は繰り返し実行しても同じ設定を増殖させないよう設計されています。

`h5i init`を新規プロジェクトで実行した場合は、通常この案内も含まれるため、必ず追加実行する必要はありません。

実行後は差分を確認します。

```powershell
git status --short
git diff --check
git diff
```

h5iが追加した英語の指示と同じ内容を、日本語で二重に追記する必要はありません。

同じルールを重複させると、将来片方だけ更新されて内容が食い違う原因になります。

### 15. 新しいチャットでAGENTS.mdを読み込ませる

OpenAI公式説明では、Codexは実行開始時に`AGENTS.md`から指示チェーンを組み立てます。

進行中のチャットで`AGENTS.md`を追加または変更した場合は、新しいチャットを開始するのが確実です。

次の文章はPowerShellではなく、Codexの入力欄へ貼り付けます。

**Codexの入力欄へ貼り付ける**

```text
このプロジェクトのAGENTS.mdを確認してください。

h5iの指示に従い、長い出力が想定される非対話式コマンドは、
h5i capture run経由で実行してください。

元の出力は、原因調査に必要な場合だけh5i recall objectで確認してください。

最初にh5i --version --jsonとh5i doctor --jsonを実行し、
結果を簡潔に報告してください。
```

これはCodexへの依頼文です。

PowerShell、コマンドプロンプト、Git Bash、WSLへ入力するものではありません。

`AGENTS.md`が正しく読み込まれていれば、毎回この文章を貼り付ける必要はありません。

### 16. Codexがh5i経由で実行しているか確認する

h5iの導入後、Codexの入力欄から、テストやビルドなど長い出力が予想されるコマンドを依頼します。

Codexがコマンドを実行すると、チャット画面に実行履歴が表示されます。実行履歴が折りたたまれている場合は、クリックして開いてください。

実際に使用されたコマンドが、次のように表示されていればh5i経由で実行されています。

```powershell
h5i capture run -- npm test
```

確認するポイントは、元のコマンドの先頭に`h5i capture run --`が付いているかどうかです。

## h5iの保存動作と基本操作

### 17. h5iが長い出力を保存できるか確認する

動作確認用に400行のサンプル文字列を生成し、長い出力がh5iへ保存されるか確認します。この操作によって、作業中のファイルが書き換えられることはありません。

**Codexの統合ターミナル（PowerShell）で実行**

```powershell
h5i capture run -- powershell.exe -NoProfile -Command "1..400 | ForEach-Object { Write-Output ('sample line ' + `$_) }"
```

実行すると、400行の全文ではなく、整理された短い結果と、保存した出力を識別するIDが表示されます。

続いて、保存された出力の一覧を確認します。

```powershell
h5i recall objects
```

一覧の先頭に新しい項目とIDが表示されれば、h5iの保存機能は正常に動作しています。

### 18. 2,048バイト未満の正常出力

`h5i capture run`が出力を保存して要約する既定のしきい値は、2,048バイトです。

* 2,048バイト以上：元の出力をh5iへ保存し、短く整理した結果を表示
* 正常終了して2,048バイト未満：保存せず、元の出力をそのまま表示
* 失敗して終了：2,048バイト未満でも保存し、短く整理した結果を表示

正常終了した短いコマンドをh5i経由で実行しても、IDが表示されない場合がありますが、異常ではありません。

ただし、`h5i recall object`や`h5i recall objects`など、保存内容を読むためのh5iコマンドは例外です。これらはh5iで包んでも再保存や要約をせず、そのまま表示されます。

短い正常出力も必ず保存したい場合は、`--min-bytes 0`を指定します。

**Codexの統合ターミナル（PowerShell）で実行**

```powershell
h5i capture run --min-bytes 0 -- git status
```

### 19. h5i capture runの主なオプション

よく使う主なオプションは次のとおりです。

* `--min-bytes N`：保存と要約を開始する出力サイズ
* `--token-budget N`：要約トークン数の目安
* `--budget N`：要約へ含める最大行数
* `--kind test|log|json|diff|generic`：出力種類を明示
* `--format compact|structured|json|summary`：表示形式を変更
* `--file パス`：関係するファイルを記録
* `--quiet`：末尾のポインター表示を抑制

基本構文は、`h5i capture run -- <コマンド> [引数...]`です。

山括弧で囲んだ部分は説明用であり、そのまま入力するものではありません。

たとえば、Node.jsプロジェクトで`npm test`を実行する場合は、次のように入力します。これは環境別の使用例であり、すべての読者が実行する確認手順ではありません。

```powershell
h5i capture run -- npm test
```

### 20. 終了コードは引き継がれる

終了コードとは、実行したコマンドが成功したか、失敗したかを示す数値です。

`h5i capture run`は、包んだコマンドの終了コードを引き継ぎます。

テストが失敗したのに、h5iが成功として返す仕組みではありません。

そのため、テスト、ビルド、リンターなどを包むラッパーとして使用できます。

ただし、次のようなコマンドには向きません。

* 途中で確認入力を求めるコマンド
* パスワード入力を求めるコマンド
* 対話画面を継続的に操作するコマンド
* 終了せず常時表示を続ける開発サーバー

基本的には、実行後に結果が返る非対話式コマンドで使用します。

### 21. PowerShellのパイプを使う場合

単純な外部コマンドは、そのまま`--`の後ろへ書けます。

```powershell
h5i capture run -- git status
```

PowerShellのパイプやPowerShell固有のコマンドレットを使う場合は、PowerShell自体を明示して実行します。

```powershell
h5i capture run -- powershell.exe -NoProfile -Command `
    'Get-ChildItem -Recurse | Select-Object FullName'
```

複雑な処理は、PowerShellスクリプトへ保存してから実行する方が安全です。

```powershell
h5i capture run -- powershell.exe -NoProfile -File .\scripts\check.ps1
```

### 22. 保存された出力の一覧を見る

すべての保存項目を新しい順に表示します。

**Codexの統合ターミナル（PowerShell）で実行**

```powershell
h5i recall objects
```

失敗した結果だけを表示します。

```powershell
h5i recall objects --status failed
```

特定のツールに絞ります。

```powershell
h5i recall objects --tool pytest
```

一覧で必要な項目を絞り込み、関係するIDだけを読むことがトークン節約につながります。

### 23. 保存された元の出力を読む

一覧に表示されたIDを使い、元の出力を確認します。

```powershell
h5i recall object ID
```

`ID`を実際のIDへ置き換えてください。

短い要約だけを再表示します。

```powershell
h5i recall object ID --summary
```

保存情報を含むマニフェストを確認します。

```powershell
h5i recall object ID --manifest
```

構造化結果をJSON形式で表示します。

```powershell
h5i recall object ID --format json
```

最初は要約を確認し、それだけでは原因が分からない場合に元の出力を読む方法が適しています。

### 24. 元の出力を確認した方がよい場面

要約だけで判断しない方がよい場面もあります。

* 正確なエラーメッセージが必要なとき
* 警告を見落としたくないとき
* 数値を正確に比較するとき
* 変更された行を詳しく確認するとき
* テスト失敗の原因を掘り下げるとき
* 権限やセキュリティに関係するとき
* ファイル削除やデータ変更に関係するとき

Codexへ確認させる場合は、対象を絞ります。

**Codexの入力欄へ貼り付ける**

```text
h5i recall objectsを確認し、
今回のテスト失敗に関係するIDだけ元の出力を読んで、
原因を調べてください。
```

すべての保存ログを無条件に読み込ませると、トークン削減の効果が小さくなります。

### 25. 統合ターミナルで自分が実行する場合

統合ターミナルでは、利用者自身もPowerShellコマンドを実行できます。

OpenAI公式説明では、ChatGPTは現在の統合ターミナル出力を参照できます。

そのため、自分で長いコマンドを実行する場合も、h5i経由にしておくと扱いやすくなります。

次は、Node.jsプロジェクトでテストを実行する場合の例です。すべての読者が実行する共通手順ではありません。

```powershell
h5i capture run -- npm test
```

Codexへ依頼する場合は、次のように入力できます。

**Codexの入力欄へ貼り付ける**

```text
テストをh5i capture run経由で実行してください。

失敗があれば要点だけを報告し、
詳しい確認が必要な場合だけ元の出力を読んでください。
```

Codexとは別に開いたPowerShellでコマンドを実行し、その出力を会話へ貼り付けず、Codexにも参照させない場合、その出力をCodexが読むためのコンテキストは使われません。

## Codexでh5iを使用するときの注意点

### 26. サンドボックスと承認設定

h5iを使っても、Codexのサンドボックスや承認設定は無効になりません。

h5i経由で実行するコマンドも、Codexが実行する以上、Codexの権限制限を受けます。

Windows版アプリでは、PowerShellで動くWindowsネイティブのサンドボックスと、WSLを使用するLinux側のサンドボックスが別に説明されています。

この記事ではWindowsネイティブ環境を対象にします。

導入直後は、承認を求める設定やプロジェクト範囲のサンドボックスを維持してください。

h5iは出力の保存、要約、監査を行うツールであり、Codexのサンドボックスを置き換えるものではありません。

### 27. Codexのワークツリーを使用する場合

ChatGPTデスクトップアプリでは、チャットごとにGitワークツリーを使用することがあります。

統合ターミナルは、そのチャットが使用しているプロジェクトまたはワークツリーを基準に開きます。

現在位置とブランチを確認します。

**Codexの統合ターミナル（PowerShell）で実行**

```powershell
Get-Location
git rev-parse --show-toplevel
git branch --show-current
h5i doctor --json
```

元の作業フォルダーとCodexのワークツリーでは、ブランチやファイル状態が異なる場合があります。

h5iを確認するときは、Codexが実際に作業しているGitルートを基準にしてください。

### 28. h5iの元ログは必ず永久保存されるわけではない

h5iのマニフェストはGit参照に残りますが、元の大きな出力はローカル保存領域に置かれます。

次の操作や状況によって、元ログがローカルに存在しなくなる場合があります。

* h5iのガベージコレクションを実行した
* `.git/.h5i/objects/`を削除した
* 別のPCへマニフェストだけを移した
* 元ログを共有せずにローカル環境を失った

元ログが存在しない場合、h5iは存在しないことを明示し、要約を元ログの代わりとして偽装しません。

重要なログを長期保存または他のPCと共有する場合は、h5i公式の`objects push`、`objects pull`、`share push`などを確認してください。

## h5iの更新

### 29. h5iを更新する

新しいバージョンが公開された場合は、公式リリースページから新しいWindows x64版をダウンロードします。

更新の流れは次のとおりです。

1. 公式リリースページで最新版を確認する
2. Windows x64版ZIPと同じバージョンの`.sha256`をダウンロードする
3. SHA-256を確認する
4. h5iを使用しているPowerShellとChatGPTデスクトップアプリを終了する
5. 現在の`h5i.exe`をバックアップする
6. 新しい`h5i.exe`へ置き換える
7. ChatGPTデスクトップアプリを開き直す
8. バージョンとプロジェクト状態を確認する

現在の実行ファイルをバックアップします。

**Windows側のPowerShellで実行**

```powershell
$installDir = Join-Path `
    $env:LOCALAPPDATA `
    'Programs\h5i'

$source = Join-Path $installDir 'h5i.exe'
$backup = Join-Path $installDir 'h5i.exe.bak'

Copy-Item `
    -LiteralPath $source `
    -Destination $backup `
    -Force
```

更新後、対象プロジェクトで確認します。

**Codexの統合ターミナル（PowerShell）で実行**

```powershell
h5i --version --json
h5i doctor --json
```

エージェント向け案内を最新版へ合わせる場合は、次を実行します。

```powershell
h5i objects setup
```

実行後は、差分を確認します。

```powershell
git status --short
git diff --check
git diff
```

## h5iのアンインストール

### 30. h5iをアンインストールする

この記事ではWindowsインストーラーを使用していません。

そのため、Windowsの「インストールされているアプリ」には表示されない場合があります。

**h5i本体を削除する**

PowerShell、ChatGPTデスクトップアプリ、VS CodeなどのIDEをすべて終了します。

Windowsのユーザー環境変数を開き、`Path`からh5iフォルダーを指している項目を削除します。

登録内容は、環境によって次のいずれかで表示されます。

```text
%LOCALAPPDATA%\Programs\h5i
```

```text
C:\Users\ユーザー名\AppData\Local\Programs\h5i
```

続いて、エクスプローラーのアドレスバーへ次を入力します。

```text
%LOCALAPPDATA%\Programs
```

`h5i`フォルダーがあることを確認します。

PowerShellを開き、次を実行します。

**Windows側のPowerShellで実行**

```powershell
Remove-Item -LiteralPath "$env:LOCALAPPDATA\Programs\h5i" -Recurse -Force
```

エクスプローラーへ戻って画面を更新し、`h5i`フォルダーが削除されていることを確認します。

PowerShellを終了して、もう一度開き直します。

次を実行します。

**Windows側のPowerShellで実行**

```powershell
Get-Command h5i -ErrorAction SilentlyContinue | Select-Object -ExpandProperty Source
```

何も表示されなければ、h5i本体は削除され、PowerShellからも認識されていません。

別の場所にある`h5i.exe`のパスが表示された場合は、表示された配置場所を確認してください。


**プロジェクト内に残るh5iデータと設定**

h5i本体を削除しても、各Gitプロジェクト内のデータや設定は自動では削除されません。

主に次の場所へ残る可能性があります。

* `.git\.h5i\`：h5iの保存データ
* `AGENTS.md`：h5iが追加したエージェント向け案内
* `refs/h5i/*`：Git内部に保存されたh5iの参照

これらには、保存したコマンド出力、作業履歴、監査情報、プロジェクト固有の指示が含まれる可能性があります。

内容が分からない場合は削除しないでください。

`AGENTS.md`からh5i部分を削除する場合も、他のプロジェクトルールまで消さないように差分を確認してください。

## 困ったとき

**h5iが見つからない**

**表示例**

```text
h5i : The term 'h5i' is not recognized ...
```

主な原因は、`h5i.exe`の配置またはPath設定です。

次を確認します。

* `%LOCALAPPDATA%\Programs\h5i\h5i.exe`が存在するか
* ユーザー環境変数のPathへフォルダーを登録したか
* Path設定後にPowerShellを開き直したか
* ChatGPTデスクトップアプリを完全に終了したか
* 新しい統合ターミナルを開いたか

フルパスで確認します。

```powershell
$h5iExe = Join-Path `
    $env:LOCALAPPDATA `
    'Programs\h5i\h5i.exe'

& $h5iExe --version --json
```

フルパスで動く場合は、Path設定を見直します。

**Windows側のPowerShellでは動くがCodexでは動かない**

ChatGPTデスクトップアプリが、Path変更前から起動していた可能性があります。

1. ChatGPTデスクトップアプリを完全に終了します。
2. Windows側のPowerShellで`h5i --version --json`を確認します。
3. ChatGPTデスクトップアプリを起動します。
4. 対象プロジェクトで新しいチャットを開始します。
5. 新しい統合ターミナルを開きます。
6. 次を実行します。

```powershell
Get-Command h5i
h5i --version --json
```

**Codexがh5i capture runを使わない**

現在位置と`AGENTS.md`を確認します。

```powershell
Get-Location
git rev-parse --show-toplevel

if (Test-Path -LiteralPath '.\AGENTS.md') {
    Select-String `
        -Path '.\AGENTS.md' `
        -Pattern 'h5i capture run'
}
```

記述がない場合は、次を実行します。

```powershell
h5i objects setup
```

差分を確認した後、新しいチャットを開始します。

それでも付け忘れる場合は、Codexへの依頼文で`h5i capture run`経由と明示し、実際に実行したコマンドを報告させます。

**Codexの入力欄へ貼り付ける**

```text
テストをh5i capture run経由で実行してください。
実際に実行したコマンドも報告してください。
```

**h5i capture runを実行してもIDが表示されない**

コマンドが正常終了し、出力が2,048バイト未満だった可能性があります。

失敗したコマンドは、出力が短くても保存対象です。

短い出力も保存する場合は、次を実行します。

```powershell
h5i capture run --min-bytes 0 -- git status
```

**WSLではh5iが見つからない**

この記事で配置したのはWindows版`h5i.exe`です。

統合ターミナルをWSLにしている場合、Windows向け手順をそのまま使わないでください。

この記事どおりに進める場合は、統合ターミナルをPowerShellにします。

WSLで使用する場合は、WSL側へLinux版h5iを導入します。

**h5i doctorで警告やエラーが出る**

`h5i doctor`は、h5iの保存領域やGit参照の状態を診断します。

まず表示された内容を確認してください。

意味が分からないまま、すぐに次を実行しないでください。

```powershell
h5i doctor --repair
```

修復前に、公式マニュアルとエラー内容を確認します。

必要に応じて、h5iの回復用データをエクスポートできます。

これは単なる診断結果ではなく、`.git/.h5i`とGit参照情報を含む回復用コピーです。

誤ってGitへ追加しないよう、プロジェクトの外にある一時フォルダーへ出力します。

```powershell
$backupDir = Join-Path `
    $env:TEMP `
    ("h5i-backup-" + (Get-Date -Format 'yyyyMMdd-HHmmss'))

h5i doctor --export $backupDir

Write-Host "h5i回復用データの出力先: $backupDir"
```

**h5i init後に意図しない変更が出た**

次で差分を確認します。

```powershell
git status --short
git diff --check
git diff
```

以前からある`AGENTS.md`のルールやプロジェクト固有設定を、確認せず削除しないでください。

状態が分からないまま、リポジトリ全体をリセットする操作も避けてください。

## まとめ：要約だけを読み、必要なログだけ戻す

Codexデスクトップでh5iを使う目的は、長いログを消すことではありません。

元ログを失わずに、Codexの作業コンテキストへ入る量だけを減らすことです。

導入の要点は次のとおりです。

1. 公式GitHubからWindows x64版h5iとSHA-256ファイルをダウンロードする
2. SHA-256を確認して`h5i.exe`を配置する
3. h5iのフォルダーをユーザー環境変数のPathへ追加する
4. ChatGPTデスクトップアプリとPowerShellを開き直す
5. 統合ターミナルをPowerShellに設定する
6. 対象のGitプロジェクトで`h5i init`を実行する
7. `AGENTS.md`のh5iルールと差分を確認する
8. 新しいチャットで指示を読み込ませる
9. 長い出力を`h5i capture run`経由で実行する
10. 必要な場合だけ`h5i recall object`で元ログを読む

h5iをインストールしただけでは、トークン消費は減りません。

Codexが実際に`h5i capture run`を使用するよう、`AGENTS.md`のルールを確認し、必要に応じて依頼文でも実行方法を明示する必要があります。

また、要約だけでは正確に判断できない場面では、対象IDを絞って元ログを確認してください。

h5iは、長い出力を捨てるツールではありません。

**Codexには要点だけを渡し、詳しい証拠は必要なときに戻せる状態へ分けるツール**です。

## 公式情報

* [h5i最新リリース](https://github.com/h5i-dev/h5i/releases/latest)
* [h5i公式マニュアル](https://h5i.dev/manual/)
* [h5iのトークン削減に関する公式記事](https://h5i.dev/blog/token-reduction-object-store/)
* [ChatGPTデスクトップアプリ](https://learn.chatgpt.com/docs/app)
* [Windows版ChatGPTデスクトップアプリ](https://learn.chatgpt.com/docs/windows/windows-app)
* [Codex統合ターミナル](https://learn.chatgpt.com/docs/integrated-terminal)
* [CodexのAGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md)

この記事は、2026年7月31日時点のh5i v0.3.0と、Windows版ChatGPTデスクトップアプリ内のCodexを対象にしています。
