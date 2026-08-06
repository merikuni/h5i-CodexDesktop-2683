# h5i × Windows版Codexデスクトップ 【保存版】完全マニュアル

**長いコマンド出力はh5iに保存。Codexには要点だけを返して、トークン消費を抑える**

h5iのダウンロード、インストール、初期設定、`AGENTS.md`によるCodexとの連携、長いコマンド出力の保存と確認、更新、アンインストールまでを詳しく解説します。

Codexでプログラムの作成や修正を進めていると、ファイルの検索や動作確認などのコマンドが実行され、大量のログが取り込まれることがあります。このような必要としないログまで取り込まれると、多くのトークンが消費されてしまいます。

この「大量ログによるトークンの無駄遣い」を減らすために活用したいのが、コマンド出力管理ツール「h5i」です。長くなりがちなコマンド出力を保存し、Codexには要約や必要な情報だけを返すことで、ログによるトークン消費を抑えます。

h5iが特に力を発揮するのは、プログラムの作成や修正に伴って発生する長いコマンド出力です。大量のログによる無駄なトークン消費をピンポイントで抑え、Codexをより効率よく活用できます。

本記事では、h5iで抑えられるトークン消費の範囲をはじめ、Windows x64版のダウンロードと安全確認、PowerShellを使ったインストール、`AGENTS.md`によるCodexとの連携、長いコマンド出力の保存・確認方法まで、初心者でも迷わず操作できるように、実際の手順に沿って詳しく解説します。

更新、アンインストール、トラブル発生時の対処方法もまとめた、導入後も繰り返し確認できる保存版マニュアルです。


**この記事で分かること**

* h5iで抑えられるトークン消費の範囲
* Windows版h5iのダウンロードと安全確認
* PowerShellを使ったインストール方法
* Codexと`AGENTS.md`を連携させる方法
* 長いコマンド出力を保存して必要な情報だけ確認する方法
* 更新、アンインストール、トラブル発生時の対処方法

## 結論：長いログによる無駄なトークン消費を抑える

Windows版ChatGPTデスクトップアプリでCodexを使っていると、テスト、ビルド、リンター、検索、`git diff`などから大量の出力が返ることがあります。

そのままCodexに読ませると、必要なエラー数行だけでなく、大量の成功ログや進捗表示まで作業コンテキストへ入ります。

`h5i capture run`を使うと、長い出力の全文をプロジェクト内のh5i保存領域へ残し、Codexには短く整理した結果だけを返せます。

h5iを使わず、Codexがコマンドを直接実行する例は次のとおりです。

```powershell
npm test
```

h5iを使った場合は、次のように実行されます。

```powershell
h5i capture run -- npm test
```

h5iは、長い出力の元データを保存したうえで、終了コードと要点を短く返します。

対応しているテストランナーやリンターなどでは、失敗件数、主なエラー、該当ファイルなども構造化されます。対応していないコマンドでは、取得できる範囲の汎用的な結果が返ります。

詳しいログが必要になった場合だけ、保存された出力を読み直します。`ID`は、`h5i recall objects`の一覧に表示された実際のIDへ置き換えてください。


```powershell
h5i recall object `ID`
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

**公式ベンチマークの「95.8％削減」は常に出る数値ではない**

h5i公式ベンチマークでは、`pytest`、`cargo test`、`tsc`、`go build`、ノイズの多いサービスログ、大規模JSONの6種類の出力を合計し、エージェントのコンテキストへ入るトークン数が27,942から1,176へ減少しました。削減率は95.8％です。

ただし、これはベンチマーク対象となった6種類の出力を合計した結果です。Codex全体のトークン消費が95.8％減るという意味ではなく、すべての環境やコマンドで同じ削減率になるわけでもありません。

成功行が大量に並ぶテストログは大きく減らせますが、すべての行が重要な診断結果であるリンター出力などは、削減率が低くなる場合があります。

正確には、**長い出力のうち不要な部分をコンテキストへ入れず、必要な情報と元ログの両方をシステムに残せる仕組み**です。

**使用する名称**

OpenAIの正式な製品名は「ChatGPTデスクトップアプリ」です。

この記事では、Windows版ChatGPTデスクトップアプリ内でCodexを使用する環境を、読みやすくするために「Codexデスクトップ」と表記します。

対象は次の環境です。

* Windows版ChatGPTデスクトップアプリ
* Windowsネイティブ環境で動作するCodex
* Windows x64版h5i
* PowerShell
* Gitで管理されたローカルプロジェクト

Codex CLI、VS Code拡張機能、WSL内へLinux版h5iを導入する手順は対象外です。

**Codexエージェントの実行環境と統合ターミナルは別に設定される**

Windows版ChatGPTデスクトップアプリでWindowsネイティブのCodexエージェントを使用すると、CodexはPowerShellでコマンドを実行します。
一方、画面右上から開く統合ターミナルは、利用者がコマンドを入力したり、実行結果を確認したりするための機能です。Codexエージェントの実行環境とは別に設定でき、インストール状況に応じてPowerShell、コマンドプロンプト、Git Bash、WSLを選択できます。
この記事では、利用者が統合ターミナルへ入力するコマンドをPowerShell用に統一します。そのため、統合ターミナルをPowerShellに設定します。

**コマンドを入力する場所**

この記事には、PowerShellで実行するコマンドと、Codexへ渡す依頼文（プロンプト）が含まれます。

入力場所を間違えないように、次の3種類に分けて表記します。

**Windows側のPowerShellで実行**

WindowsのスタートメニューまたはWindows Terminalから開いたPowerShellへ入力します。

主に次の作業で使用します。

* h5iのダウンロード後の確認
* SHA-256の照合
* `h5i.exe`の配置
* `Path`の設定後の動作確認
* h5i本体の更新や削除

**Codexの統合ターミナル（PowerShell）で実行**

Codexデスクトップ内で対象プロジェクトを開き、右上のターミナルアイコンから開いた統合ターミナルへ入力します。
この記事では、統合ターミナルをPowerShellに設定したものとします。つまり、このCodexデスクトップの統合ターミナルは、PowerShellで開くということです。

主に次の作業で使用します。

* Gitリポジトリの確認
* `h5i init`
* `h5i objects setup`
* `h5i capture run`
* `h5i recall objects`

**Codexの入力欄へ貼り付ける**

ChatGPTデスクトップアプリ内のCodex入力欄へ、作業の依頼文として貼り付けます。

注意：PowerShellコマンドではありません。

```text
このプロジェクトのAGENTS.mdを確認してください。
```

**PowerShell用コマンドを入力してはいけない場所**

この記事でPowerShell用として掲載しているコマンドは、次の場所へそのまま入力しないでください。

* コマンドプロンプト
* Git Bash
* WSLのLinuxターミナル
* Codexの入力欄


**検証時点とh5iのバージョン**

本記事は、2026年8月6日時点の公式情報を基にしています。

* h5i公式GitHubリリース
* h5i公式マニュアル
* h5i公式トークン削減記事
* OpenAI公式のWindows版ChatGPTデスクトップアプリ説明
* OpenAI公式の統合ターミナル説明
* OpenAI公式の`AGENTS.md`説明

2026年8月6日時点で、h5iの最新正式版は`v0.3.0`です。

Windows x64向けには、次のZIPファイルが配布されています。

```text
h5i-v0.3.0-x86_64-pc-windows-msvc.zip
```

同じリリースにはSHA-256確認用ファイルもあります。

```text
h5i-v0.3.0-x86_64-pc-windows-msvc.zip.sha256
```

h5i `v0.3.0`の公式配布対象には、Windows ARM64版は含まれていません。

そのため、本記事ではWindows x64を対象にします。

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

この記事では、その中から「長いコマンド出力をコンテキスト外へ保存する機能」を中心に扱います。

### h5iが保存するもの

`h5i capture run`の出力が保存対象になった場合、次の2種類のデータとして保存されます。

* 元の出力全文：`.git/.h5i/objects/`配下に保存されるローカルデータ
* 元の出力を指す情報と要約：`refs/h5i/objects`に保存されるマニフェスト

Git参照とは、Git内部で履歴や保存情報を指し示す仕組みです。通常のプロジェクトフォルダーとして表示される場所ではありません。

通常の`git push`では、`.git/.h5i/`や`refs/h5i/*`にあるh5iのデータは自動的に共有されません。

マニフェストと要約は、`h5i share push`で共有できます。ただし、元の出力全文は含まれません。元の出力全文も共有する場合は、別途`h5i objects push`を実行します。容量が大きくなりやすいため、元の出力全文は標準ではローカルに保存されます。

## 導入前に確認するもの

次の環境を準備してください。

* Windows 10またはWindows 11のx64環境
* Windows版ChatGPTデスクトップアプリ
* PowerShell
* Git
* ローカルの作業フォルダー
* その作業フォルダーをGitリポジトリとして管理できる状態

GitHubアカウントやGitHub上のリモートリポジトリは必須ではありません。

ローカルのGitリポジトリだけでもh5iを使用できます。

### 導入の流れ

この記事では、次の順番で設定します。

1. Windowsがx64か確認する
2. h5iを公式GitHubからダウンロードする
3. SHA-256を確認する
4. `h5i.exe`を配置する
5. ユーザー環境変数の`Path`へ追加する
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

次のように表示されていれば、Windows x64環境です。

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

`x64`と表示された場合は、Windows x64環境です。

`ARM64`、`x86`、または「その他のアーキテクチャ」と表示された場合は、Windows x64版h5iを使用しないでください。

`Win32_OperatingSystem`の`OSArchitecture`は、32ビットOSか64ビットOSかを確認する情報です。x64とARM64を確実に区別する目的では使用しません。

### 2. h5iを公式GitHubからダウンロードする

2026年8月6日時点、最新版のh5i `v0.3.0`と、Windows版ChatGPTデスクトップアプリ内のCodexを対象にしています。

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

このIDから実際の保存先を取得するため、「ダウンロード」フォルダーを別のドライブなどへ移動している場合にも対応できます。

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

### 4. `h5i.exe`を配置する

`h5i.exe`をユーザー単位で管理しやすい次の場所へ配置します。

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
4. エクスプローラーのアドレスバーへ`%LOCALAPPDATA%\Programs`と入力します。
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

**ダウンロード元の情報が原因で実行を止められた場合**

公式GitHubからダウンロードしたZIPファイルのSHA-256が一致し、そこから展開した`h5i.exe`であることを確認できた場合に限り、Windowsが付けたブロック情報を解除できます。

`Unblock-File`で解除できるのは、インターネットから取得したファイルとしてWindowsが付けたブロック情報です。Microsoft Defenderや組織のセキュリティポリシーによるブロックを解除するコマンドではありません。

Microsoft Defenderや組織のセキュリティポリシーによって実行を止められた場合は、このコマンドで回避せず、表示された警告内容を確認してください。

**Windows側のPowerShellで実行**

```powershell
$h5iExe = Join-Path `
    $env:LOCALAPPDATA `
    'Programs\h5i\h5i.exe'

Unblock-File -LiteralPath $h5iExe
```

出所を確認できない`h5i.exe`に対して実行しないでください。

### 5. ユーザー環境変数の`Path`へ追加する

`h5i.exe`が入っているフォルダーを、ユーザー環境変数の`Path`へ追加します。

登録するのは`h5i.exe`そのものではなく、次のフォルダーです。

```text
%LOCALAPPDATA%\Programs\h5i
```

**画面から設定する方法**

1. Windowsのスタートメニューを開きます。
2. 「環境変数」と検索します。
3. 「環境変数を編集」を開きます。
4. 「環境変数」を押します。
5. 上側の「ユーザー環境変数」にある「`Path`」を選びます。
6. 「編集」を押します。
7. 「新規」を押します。
8. `%LOCALAPPDATA%\Programs\h5i`を追加します。
9. 同じパスが重複していないことを確認します。
10. 「OK」を押して閉じます。

システム環境変数ではなく、ユーザー環境変数の`Path`へ追加します。

### 6. PowerShellとChatGPTデスクトップアプリを開き直す

`Path`を変更した後は、変更前から開いていたアプリを終了します。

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

`Path`経由では見つからない場合、フルパスで直接確認します。

**Windows側のPowerShellで実行**

```powershell
$h5iExe = Join-Path `
    $env:LOCALAPPDATA `
    'Programs\h5i\h5i.exe'

& $h5iExe --version --json
```

フルパスでは実行できるのに`h5i --version --json`では見つからない場合、h5i本体ではなく`Path`設定を見直します。

## Codexでh5iを使う準備をする

### 8. 統合ターミナルをPowerShellに設定する

ChatGPTデスクトップアプリの設定を開き、既定の統合ターミナルとしてPowerShellを選択します。

設定は、アプリのメニューから開けます。Windowsでは、次のショートカットでも開けます。

```text
Ctrl + ,
```

Windows版アプリでは、インストールされている環境に応じて、次のような統合ターミナルが候補として表示されます。

* PowerShell
* コマンドプロンプト
* Git Bash
* WSL

変更した設定は、新しく開く統合ターミナルに反映されます。

すでに統合ターミナルを開いている場合は、ChatGPTデスクトップアプリを再起動するか、新しいチャットを開始してください。

設定後、画面右上のターミナルアイコンから統合ターミナルを開き、PowerShellで起動したことを確認します。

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

### 10. 作業フォルダーがGitで管理されているか確認する

h5iは、Gitで変更履歴を管理している作業フォルダー内で初期設定します。

このような、Gitで管理されているフォルダーを「Gitリポジトリ」と呼びます。

まず、Codexで開いている作業フォルダーがGitリポジトリになっているか確認します。


**Codexの統合ターミナル（PowerShell）で実行**

```powershell
git rev-parse --show-toplevel
```

フォルダーの場所が表示された場合は、現在の作業フォルダーがすでにGitで管理されています。

そのまま次の手順へ進んでください。


Gitリポジトリではないというエラーが出た場合は、現在位置をもう一度確認します。

**Codexの統合ターミナル（PowerShell）で実行**

```powershell
Get-Location
```

新しく作った対象フォルダーをGitで管理する場合だけ、対象フォルダー内で次を実行します。

```powershell
git init
```

注意：ユーザーフォルダー全体や、別のプロジェクトで誤って`git init`を実行しないでください。

## h5iをプロジェクトへ初期設定する

ここまでで、h5iをWindowsから実行し、対象のGitリポジトリを開く準備ができました。

ただし、ここまでの作業だけではトークン消費は減りません。

Codexが実際にh5iを使うための設定は、ここからです。

ここから先では、次の作業を行います。

* h5iをプロジェクトへ初期設定する
* `AGENTS.md`のh5iルールを確認し、ない場合だけ追加する
* Codexが長い出力をh5i経由で処理するか確認する
* 保存されたログを必要なときだけ読み直す

### 11. h5iをプロジェクトへ初期設定する

正しいGitリポジトリを開いていることを確認し、初期設定前の状態を確認します。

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

`h5i init`は、現在のGitリポジトリにh5iの保存領域を作り、エージェント向けのファイルを追加または変更します。

h5i `v0.3.0`では、主に次の場所が対象になります。

* `.git/.h5i/`：h5iの保存領域
* `AGENTS.md`：Codex向けの指示
* `.claude/h5i.md`と`CLAUDE.md`：Claude Code向けの指示
* `PERSONA.md`：エージェントの作業スタイルを設定するためのファイル
* `.gitignore`：`PERSONA.md`をGitの管理対象から外す設定

すでに同じファイルがある場合は、新規作成ではなく内容が追加されることがあります。

今回の記事で使用するのは、`.git/.h5i/`の保存領域と、`AGENTS.md`に追加される長い出力の処理ルールです。Claude Code向けの設定、作業コンテキストの同期、h5i経由のコミット、エージェント間のメッセージ機能は使用しません。

h5i公式マニュアルでは、`h5i init`は各Gitリポジトリで最初に1回実行するコマンドとされています。

初期設定後、状態を確認します。

```powershell
h5i doctor --json
```

`h5i doctor`は、h5iの保存領域とGit参照の状態を確認します。

`--repair`を付けなければ、通常は診断だけを行います。

### 12. `h5i init`による変更を確認する

`h5i init`を実行したら、プロジェクトに追加または変更されたファイルを確認します。

Codexの統合ターミナル（PowerShell）で、次を実行します。

```powershell
git status --short
```

変更されたファイルや、新しく追加されたファイルが一覧で表示されます。

表示の先頭にある主な記号は、次の意味です。

* `M`：既存のファイルが変更されている
* `??`：新しいファイルが追加されている

`AGENTS.md`が表示されていることと、見覚えのないファイルが大量に追加されていないことを確認してください。

続いて、プロジェクト内の`AGENTS.md`をVS CodeまたはCodexで開き、内容を確認します。

`AGENTS.md`が以前からあった場合は、次の点を確認してください。

* 以前から記載されていた内容が残っている
* プロジェクトのルールが削除されていない
* h5iに関するルールが追加されている

`AGENTS.md`が今回新しく作成された場合は、h5iに関するルールが記載されていることを確認してください。

h5i `v0.3.0`が生成する`AGENTS.md`には、`h5i capture run`による長い出力の保存だけでなく、作業コンテキスト、コミット、メッセージ、共有に関する指示も含まれます。

これらはh5i CLIの機能です。ChatGPTデスクトップアプリの機能名や設定項目ではありません。

今回の記事では長い出力の保存機能だけを使用するため、次の手順で`AGENTS.md`のh5i追加部分を整理します。

h5iの管理データは`.git/.h5i/`に保存されます。

`.git/.h5i/`はGitの管理情報を保存する`.git`フォルダー内にあるため、通常の`git status --short`には表示されません。この時点で、`.git/.h5i/`の中身を直接確認する必要はありません。

内容が分からない変更や、予想していないファイルが表示された場合は、そのまま次の手順へ進まず、対象のファイルを開いて内容を確認してください。


### 13. `AGENTS.md`のh5iルールを確認する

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

`h5i capture run`などの記述が表示されれば、エージェント向けのh5i指示が追加されています。

**今回の記事で使用するh5i指示だけを残す**

h5i `v0.3.0`が追加する指示は、今回の記事で使用する範囲よりも広くなっています。

`AGENTS.md`をVS Codeなどのテキストエディターで開き、h5iが追加した部分を確認してください。

h5iを導入する前から記載されていたプロジェクト固有のルールは、そのまま残します。

h5iが追加した`## h5i Integration`セクションでは、次の見出しと、その本文・コマンド例を残します。

* `### Capturing large command output (token reduction)`

親見出しである`## h5i Integration`も残します。

今回の記事では使用しないため、h5iが追加した次の部分は削除します。

* `## Persona`
* `### Workflow`
* `### Code commits`
* `### Messaging other agents (i5h)`
* `### Sharing h5i Data`

整理後のh5i追加部分は、次の構成になります。

```text
## h5i Integration

### Capturing large command output (token reduction)

（長い出力の保存と確認に関する説明・コマンド例）
```

整理後、`AGENTS.md`に長い出力を扱う指示が残っているか確認します。

**Codexの統合ターミナル（PowerShell）で実行**

```powershell
Select-String `
    -Path '.\AGENTS.md' `
    -Pattern 'h5i capture run|h5i recall objects|h5i recall object'
```

`h5i capture run`などの記述が表示されれば、今回使用する指示は残っています。

続いて、今回使用しないh5iコマンドが残っていないか確認します。

```powershell
Select-String `
    -Path '.\AGENTS.md' `
    -Pattern 'h5i hook codex|h5i recall context|h5i capture commit|h5i msg|h5i share'
```

何も表示されなければ、今回使用しないh5i指示は残っていません。

`h5i hook codex sync`と`h5i hook codex finish`は、Codexのセッション履歴や作業コンテキストを同期するためのh5i CLIコマンドです。ChatGPTデスクトップアプリの機能ではなく、長い出力を保存する動作の確認にも必要ありません。

### 14. h5iルールが見つからない場合

`AGENTS.md`に`h5i`の指示内容が見つからない場合は、次を実行します。

**Codexの統合ターミナル（PowerShell）で実行**

```powershell
h5i objects setup
```

`h5i objects setup`は、長い出力をh5iで処理するための指示を、`AGENTS.md`などのエージェント向け指示ファイルへ追加します。

`h5i objects setup`は、長い出力を扱う指示だけを追加します。前の手順で`### Capturing large command output (token reduction)`を残している場合は、同じ内容を重複して追加しません。

注意：`h5i init`を再実行すると、取り除いた作業コンテキストやコミットなどの指示が、`AGENTS.md`へ再び追加される可能性があります。

長い出力の処理ルールを確認または更新する目的では、`h5i init`を繰り返さず、`h5i objects setup`を使用してください。やむを得ず`h5i init`を再実行した場合は、`AGENTS.md`の内容をもう一度確認します。

公式マニュアルでは、この処理は繰り返し実行しても同じ設定を増殖させないよう設計されています。

`h5i init`を新規プロジェクトで実行した場合は、通常このファイルも含まれるため、必ず追加実行する必要はありません。

実行後は差分を確認します。

```powershell
git status --short
git diff --check
git diff
```

h5iが追加した英語の指示と同じ内容を、日本語で二重に追記する必要はありません。

同じルールを重複させると、将来片方だけ更新されて内容が食い違う原因になります。

### 15. 新しいチャットで`AGENTS.md`を読み込ませる

OpenAI公式説明では、Codexは実行開始時に`AGENTS.md`から指示チェーンを組み立てます。

進行中のチャットで`AGENTS.md`を追加または変更した場合は、新しいチャットを開始するのが確実です。

次の文章はPowerShellではなく、Codexの入力欄へ貼り付けます。

**Codexの入力欄へ貼り付ける**

```text
このプロジェクトのAGENTS.mdを確認してください。

このプロジェクトでは、h5iを長いコマンド出力の保存と確認だけに使用します。

長い出力が想定される非対話式コマンドは、
h5i capture run経由で実行してください。

元の出力は、原因調査に必要な場合だけh5i recall objectで確認してください。

h5i hook codex、h5i recall context、h5i capture commit、
h5i msg、h5i shareは使用しないでください。

最初にh5i --version --jsonとh5i doctor --jsonを実行し、
結果を簡潔に報告してください。
```

この指定により、今回の記事では、長い出力の保存と確認に必要なh5i機能だけを使用します。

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

### 17. h5iが長い出力を保存できているか確認する

動作確認用に400行のサンプル文字列を生成し、長い出力がh5iへ保存されるか確認します。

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

### 19. `h5i capture run`の主なオプション

よく使う主なオプションは次のとおりです。

* `--min-bytes N`：保存と要約を開始する出力サイズ
* `--token-budget N`：要約トークン数の目安
* `--budget N`：要約へ含める最大行数
* `--kind test|log|json|diff|generic`：出力種類を明示
* `--format compact|structured|json|summary`：表示形式を変更
* `--file パス`：関係するファイルを記録
* `--quiet`：末尾のポインター表示を抑制

基本構文は、`h5i capture run -- <コマンド> [引数...]`です。

注意：山括弧で囲んだ部分は説明用であり、そのまま入力するものではありません。

たとえば、普段`npm test`でテストを実行しているNode.jsプロジェクトでは、次のように入力します。

```powershell
h5i capture run -- npm test
```

これは、プロジェクトに応じた使用例です。普段`npm test`を使用していない場合は、実行する必要はありません。


### 20. 元のコマンドの実行結果はそのまま保たれる

`h5i capture run`を使っても、元のコマンドが成功したか、失敗したかという結果は変わりません。

テストやビルドに失敗した場合に、h5iが成功として処理することはありません。

そのため、次のような、実行後に結果が表示されて終了するコマンドに使用できます。

* テスト
* ビルド
* コードチェック
* ログや一覧の出力

一方、次のような操作には向いていません。

* 実行途中で確認を求めるコマンド
* パスワードの入力を求めるコマンド
* 画面を操作しながら使うコマンド
* 終了せず、動き続ける開発サーバー

基本的には、実行すると結果が表示され、そのまま終了するコマンドに使用します。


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

### 25. 統合ターミナルから自身が実行する場合

Codexにコマンドの実行を依頼せず、自分で実行する場合は、元のコマンドの前に`h5i capture run --`を付けます。

**Codexの統合ターミナル（PowerShell）で実行**

実行例

```powershell
h5i capture run -- npm test
```


## Codexでh5iを使用するときの注意点

### 26. h5iを使ってもCodexの安全設定は変わらない

h5iを使っても、Codexの安全設定が解除されることはありません。

h5i経由で実行するコマンドも、通常のコマンドと同じく、Codexの承認設定や実行範囲の制限を受けます。

CodexデスクトップのWindowsサンドボックスは、最初の設定時にWindowsの管理者権限を求められることがあります。ChatGPTデスクトップアプリをユーザー単位でインストールしている場合でも、サンドボックスの設定に必要な権限とは別です。

h5iはコマンドの出力を保存して整理するツールであり、Codexの安全機能を解除したり、置き換えたりはしません。


### 27. Codexがワークツリーを使用している場合

ChatGPTデスクトップアプリでは、Codexが元の作業フォルダーとは別のGitワークツリーで作業することがあります。

統合ターミナルは、Codexが現在作業している場所で開きます。次のコマンドで、現在位置やブランチを確認してください。

**Codexの統合ターミナル（PowerShell）で実行**

```powershell
Get-Location
git rev-parse --show-toplevel
git branch --show-current
h5i doctor --json
```

元の作業フォルダーとCodexのワークツリーでは、ブランチやファイルの状態が異なる場合があります。

`h5i doctor --json`の結果は、Codexが現在作業している場所に対する確認結果です。


### 28. 元のコマンド出力は必ずしも永久保存ではない

h5iのマニフェストはGit側に残りますが、元の長いコマンド出力はローカルの保存領域に置かれます。

そのため、次のような場合は元の出力を確認できなくなることがあります。

* h5iのガベージコレクションを実行した
* `.git/.h5i/objects/`を削除した
* マニフェストだけを別のPCへ移した
* 元の出力を共有せずにローカル環境を失った

元の出力が見つからない場合、h5iはそのことを明示します。保存済みの要約を、元の出力であるかのように表示することはありません。

重要な出力を長期保存したい場合や、別のPCと共有したい場合は、h5i公式の`h5i objects push`、`h5i objects pull`、`h5i share push`などの共有機能を確認してください。


## h5iの更新

### 29. h5iを更新する

h5iを更新するときは、公式リリースページから最新のWindows x64版をダウンロードし、現在の`h5i.exe`をバックアップしてから入れ替えます。

更新の流れは次のとおりです。

* 公式リリースページで最新バージョンを確認する
* Windows x64版のZIPファイルと、対応するSHA-256ファイルをダウンロードする
* SHA-256が一致していることを確認する
* h5iを使用しているアプリを終了する
* 現在の`h5i.exe`をバックアップする
* 新しい`h5i.exe`へ置き換える
* ChatGPTデスクトップアプリを開き直す
* バージョンとh5iの状態を確認する
* 必要に応じて`AGENTS.md`のh5iルールを更新する

### 最新版をダウンロードする

公式リリースページから、最新のWindows x64版ZIPと、同じバージョンのSHA-256ファイルをダウンロードします。

ダウンロード後は、導入時と同じ手順でSHA-256を確認してください。

確認が完了したら、ZIPファイルを展開します。

### h5iを使用しているアプリを終了する

ファイルを入れ替える前に、次のアプリや画面を終了します。

* ChatGPTデスクトップアプリ
* VS Code
* h5iを実行したPowerShell
* h5iを使用しているその他のターミナル

すべて終了したあと、Windows側のPowerShellを新しく開きます。

### 現在の`h5i.exe`をバックアップする

新しいバージョンで問題が起きた場合に元へ戻せるよう、現在の`h5i.exe`をバックアップします。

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

次のファイルが作成されていれば、バックアップは完了です。

```text
%LOCALAPPDATA%\Programs\h5i\h5i.exe.bak
```

### 新しい`h5i.exe`へ置き換える

バックアップが完了したら、PowerShellを閉じます。

エクスプローラーで次のフォルダーを開きます。

```text
%LOCALAPPDATA%\Programs\h5i
```

展開した新しい`h5i.exe`をこのフォルダーへコピーし、現在の`h5i.exe`と置き換えます。

同じフォルダーへ配置するため、ユーザー環境変数の`Path`を設定し直す必要はありません。

### 更新後の状態を確認する

`h5i.exe`を置き換えたら、ChatGPTデスクトップアプリを開き直し、対象プロジェクトをCodexで開きます。

**Codexの統合ターミナル（PowerShell）で実行**

```powershell
h5i --version --json
h5i doctor --json
```

新しいバージョンが表示され、`h5i doctor --json`でエラーが確認されなければ、h5i本体の更新は完了です。

### `AGENTS.md`のh5iルールを更新する

新しいバージョンで`AGENTS.md`向けの指示内容が変更されている場合は、プロジェクト内のh5iルールも更新します。

作業中の変更と混ざらないように、最初に現在の状態を確認してください。

**Codexの統合ターミナル（PowerShell）で実行**

```powershell
git status --short
```

作業中の変更が表示された場合は、先にコミットするか、どのファイルを変更しているのか確認してから進めます。

続いて、次を実行します。

```powershell
h5i objects setup
```

実行後、変更されたファイルと内容を確認します。

```powershell
git status --short
git diff --check
git diff
```

`AGENTS.md`が変更されている場合は、新しく追加された内容だけでなく、自分で追加したルールが維持されていることも確認してください。

差分が表示されなければ、h5iルールの更新は不要です。

`AGENTS.md`を更新した場合は、内容を確認してGitへコミットします。その後、Codexで新しいチャットを開始し、更新後のルールを読み込ませてください。


## h5iのアンインストール

### 30. h5iをアンインストールする

h5iはWindowsインストーラーを使用していません。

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

h5i本体を削除しても、各Gitリポジトリ内のデータや設定は自動では削除されません。

主に次の場所へ残る可能性があります。

* `.git/.h5i/`：h5iの保存データ
* `AGENTS.md`：h5iが追加したエージェント向け指示文
* `refs/h5i/*`：Git内部に保存されたh5iの参照

これらには、保存したコマンド出力、作業履歴、監査情報、プロジェクト固有の指示が含まれる可能性があります。

内容が分からない場合は削除しないでください。

`AGENTS.md`から`h5i`部分を削除する場合も、他のプロジェクトルールまで消さないように差分を確認してください。

## 困ったとき

### h5iコマンドが認識されない

次のようなエラーが表示される場合は、PowerShellが`h5i.exe`を見つけられていません。

**表示例**

```text
h5i : The term 'h5i' is not recognized ...
```

主な原因は、`h5i.exe`の配置場所、ユーザー環境変数の`Path`設定、または「設定後に再起動していないこと」などです。
次の項目を確認してください。

* `%LOCALAPPDATA%\Programs\h5i\h5i.exe`が存在するか
* ユーザー環境変数の`Path`に`%LOCALAPPDATA%\Programs\h5i`を追加したか
* `Path`を設定したあとにPowerShellを開き直したか
* ChatGPTデスクトップアプリを完全に終了して開き直したか
* Codexで新しい統合ターミナルを開いたか

最初に、`h5i.exe`が指定した場所に存在するか確認します。

**Windows側のPowerShellで実行**

```powershell
$h5iExe = Join-Path `
    $env:LOCALAPPDATA `
    'Programs\h5i\h5i.exe'

Test-Path -LiteralPath $h5iExe
```

`True`と表示された場合は、`h5i.exe`が指定した場所に存在します。

`False`と表示された場合は、次の場所へ`h5i.exe`を配置してください。

```text
%LOCALAPPDATA%\Programs\h5i
```

`True`と表示された場合は、フルパスを指定してh5iが動作するか確認します。

**Windows側のPowerShellで実行**

```powershell
& $h5iExe --version --json
```

バージョン情報が表示されれば、`h5i.exe`本体は正常に動作しています。

フルパスでは動作するのに、次のコマンドでは認識されない場合は、ユーザー環境変数の`Path`設定が反映されていません。

```powershell
h5i --version --json
```

ユーザー環境変数の`Path`に、次のフォルダーが登録されているか確認してください。

```text
%LOCALAPPDATA%\Programs\h5i
```

`Path`を設定または修正したあとは、PowerShellとChatGPTデスクトップアプリを完全に終了して開き直します。

その後、Codexで新しい統合ターミナルを開き、もう一度確認してください。

**Codexの統合ターミナル（PowerShell）で実行**

```powershell
h5i --version --json
```

バージョン情報が表示されれば、`Path`設定は正常に反映されています。


### Codexが`h5i capture run`を使わない

`Get-Location`や`git status`など、出力が短いコマンドに`h5i capture run --`が付いていないだけなら、問題とは限りません。

テスト、ビルド、大量のログ出力など、出力が長くなりやすいコマンドにも付いていない場合は、現在開いているプロジェクトと`AGENTS.md`を確認します。

**Codexの統合ターミナル（PowerShell）で実行**

```powershell
$repoRoot = git rev-parse --show-toplevel
Set-Location $repoRoot

Get-Location

if (Test-Path -LiteralPath '.\AGENTS.md') {
    Select-String `
        -Path '.\AGENTS.md' `
        -Pattern 'h5i capture run'
} else {
    Write-Output 'AGENTS.mdが見つかりません。'
}
```

`git rev-parse --show-toplevel`でエラーが表示された場合は、CodexでGitリポジトリではないフォルダーを開いている可能性があります。対象プロジェクトを開き直してください。

`AGENTS.md`が見つからない場合や、`h5i capture run`を使用する記述が表示されない場合は、プロジェクトのルートで次を実行します。

**Codexの統合ターミナル（PowerShell）で実行**

```powershell
h5i objects setup
```

続いて、記述が追加されたか確認します。

```powershell
Select-String `
    -Path '.\AGENTS.md' `
    -Pattern 'h5i capture run'

git status --short
```

`AGENTS.md`へ記述が追加されていることを確認したら、新しいチャットを開始します。

それでも長い出力が予想されるコマンドをh5i経由で実行しない場合は、Codexの入力欄へ次のように入力します。

```text
このプロジェクトのAGENTS.mdを確認してください。

テストやビルドなど、長い出力が予想されるコマンドは、h5i capture run -- 経由で実行してください。

作業後、実際に実行したコマンドをそのまま報告してください。
```

Codexが報告したコマンドの先頭に、次の記述が付いていることを確認します。

```text
h5i capture run --
```

### `h5i capture run`を実行してもIDが表示されない

実行したコマンドが正常終了し、出力が2,048バイト未満だった場合、標準設定では出力が保存されません。

短い出力はそのまま表示されるため、保存した出力を識別するIDも表示されません。これはh5iの正常な動作です。

一方、コマンドがエラーで終了した場合は、出力が短くても保存対象になります。

保存されたか確認するには、実行直後に次のコマンドを実行します。

**Codexの統合ターミナル（PowerShell）で実行**

```powershell
h5i recall objects
```

一覧に新しい項目が追加されていれば、出力は保存されています。

保存機能とID表示を短い出力でテストする場合は、一時的に保存基準を0バイトへ変更します。

**Codexの統合ターミナル（PowerShell）で実行**

```powershell
h5i capture run --min-bytes 0 -- git status
```

実行結果の末尾にIDが表示されれば、保存機能は正常です。

続いて、保存された項目を確認します。

```powershell
h5i recall objects
```

`--min-bytes 0`は、短い出力まで常に保存するための通常設定ではありません。保存機能の確認が終わったら、通常は指定せずに使用します。

なお、`--quiet`を付けて実行すると、保存されていても末尾のIDは表示されません。


### `h5i doctor`で警告やエラーが出る

`h5i doctor`は、h5iの保存領域やGit参照の状態を診断するコマンドです。

通常の`h5i doctor`では診断のみが行われ、保存されているデータは変更されません。

警告やエラーが表示されても、内容を確認せずに、すぐ次のコマンドを実行しないでください。

```powershell
h5i doctor --repair
```

`--repair`は、不足しているh5iの保存用フォルダーとスキーマ情報を作成する機能です。

すべての警告やエラーを修復したり、失われたデータを元に戻したりするコマンドではありません。

修復を試す前に、現在残っているh5iのデータを回復用コピーとして書き出します。

`--export`を実行すると、`.git/.h5i/`のコピーと、h5iが使用するGit参照の一覧を記録したファイルが、指定したフォルダーへ保存されます。

誤ってプロジェクトのGitへ追加しないよう、プロジェクトの外にあるWindowsの一時フォルダーへ出力します。

**Codexの統合ターミナル（PowerShell）で実行**

```powershell
$backupDir = Join-Path $env:TEMP ("h5i-backup-" + (Get-Date -Format "yyyyMMdd-HHmmss"))

h5i doctor --export "$backupDir"

Write-Host "h5i回復用データの出力先: $backupDir"
```

エラーが表示されず、回復用データの出力先が表示されたら、エクスプローラーでフォルダーが作成されていることを確認します。

回復用データを確認した後、最初に表示された警告やエラーの内容を確認します。

不足している保存用フォルダーやスキーマ情報に関する警告である場合は、次を実行します。

**Codexの統合ターミナル（PowerShell）で実行**

```powershell
h5i doctor --repair
```

修復後、もう一度診断します。

**Codexの統合ターミナル（PowerShell）で実行**

```powershell
h5i doctor
```

警告やエラーが表示されなくなれば、修復は完了です。

同じ警告やエラーが残る場合は、`--repair`を繰り返し実行せず、表示された内容と回復用データを保管してください。


## まとめ：長いコマンド出力はh5iに保存し、Codexには要点だけを返す

h5iは、長いコマンド出力を捨てるツールではありません。元の出力を保存したうえで、Codexには要約された結果だけを返します。

これにより、元ログを残したまま、Codexの作業コンテキストへ入る情報量を抑えられます。

導入から運用までの流れは、次のとおりです。

1. Windows x64版h5iをダウンロードし、SHA-256を確認して`h5i.exe`を配置する
2. h5iのフォルダーをユーザー環境変数の`Path`へ追加し、PowerShellとChatGPTデスクトップアプリを開き直す
3. Codexの統合ターミナルをPowerShellに設定し、対象のGitリポジトリで既存の変更がないことを確認してから`h5i init`を実行する
4. 変更差分と`AGENTS.md`のh5iルールを確認し、ルールがない場合だけ`h5i objects setup`を実行して、新しいチャットを開始する
5. 長い出力が予想されるコマンドを`h5i capture run`経由で実行し、詳しい確認が必要な場合だけ`h5i recall objects`で対象を絞ってから、`h5i recall object ID`で元ログを読み出す

ただし、h5iをインストールしただけでは、長いコマンド出力によるコンテキスト消費は抑えられません。

Codexが長い出力のコマンドを、実際に`h5i capture run`経由で実行する必要があります。そのため、`AGENTS.md`にh5iの使用ルールがあることを確認し、必要に応じて依頼文でも実行方法を明示します。

通常は要約から確認し、正確なエラーメッセージや数値などが必要なときだけ、対象IDの元ログを読み出します。すべての元ログを無条件に読み込ませると、長い出力によるトークン削減の効果が小さくなります。

**Codexへ入る情報量を抑えながら、判断に必要な証拠は保存しておく。**

これが、Codexデスクトップでh5iを使う目的です。


## ご質問・ご連絡について

記事の誤記、リンク切れ、手順の分かりにくい部分などがありましたら、noteのメッセージからご連絡ください。

記事へのご感想や、仕事・執筆に関するご相談も受け付けています。

なお、利用環境によって原因が異なる個別のトラブルについては、詳しい調査や回答ができない場合があります。あらかじめご了承ください。




## 公式情報

* [h5i最新リリース](https://github.com/h5i-dev/h5i/releases/latest)
* [h5i公式マニュアル](https://h5i.dev/manual/)
* [h5iのトークン削減に関する公式記事](https://h5i.dev/blog/token-reduction-object-store/)
* [ChatGPTデスクトップアプリ](https://learn.chatgpt.com/docs/app)
* [Windows版ChatGPTデスクトップアプリ](https://learn.chatgpt.com/docs/windows/windows-app)
* [Codex統合ターミナル](https://learn.chatgpt.com/docs/integrated-terminal)
* [Codexの`AGENTS.md`](https://learn.chatgpt.com/docs/agent-configuration/agents-md)

この記事は、2026年8月6日時点のh5i `v0.3.0`と、Windows版ChatGPTデスクトップアプリ内のCodexを対象にしています。
