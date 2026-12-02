<p align="center">
  <img src="GkmStatus/Resources/app_icon_2048px.png" width="150" height="150" alt="GkmStatus Icon">
</p>

<h1 align="center">学マステータス / GkmStatus</h1>

<p align="center">
『学園アイドルマスター』のプロデューサー情報を Discord のアクティビティに表示できる<br>非公式ファンメイドアプリケーション
</p>

<p align="center">
  <a href="README.md">日本語</a> | <a href="README_en.md">English</a>
</p>

<p align="center">
  <a href="https://opensource.org/licenses/MIT"><img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License"></a>
  <a href="https://github.com/Wea017net/GkmStatus/releases/latest"><img alt="GitHub release (latest by date)" src="https://img.shields.io/github/v/release/Wea017net/GkmStatus?logo=github&label=Latest"></a>
  <a href="https://github.com/Wea017net/GkmStatus/releases"><img alt="GitHub release (total downloads)" src="https://img.shields.io/github/downloads/Wea017net/GkmStatus/total"></a>
  <img src="https://github.com/Wea017net/GkmStatus/actions/workflows/dotnet.yml/badge.svg" alt="Build Status">
</p>


<p align="center">
  <a href="https://github.com/Wea017net/GkmStatus/releases/download/v2.0.0/GkmStatus_win-x64_v2.0.0.zip"><img src="https://raw.githubusercontent.com/Wea017net/.github/refs/heads/main/GkmStatus/resources/download_win_ja.webp" height="60px" alt="download"></a>
</p>

<p align="center">
  <img src="screenshots/main_window.png" height="500" alt="Main Window">&nbsp;&nbsp;&nbsp;
  <img src="screenshots/discord_preview.png" height="500" alt="Discord Preview">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</p>

## 機能・特徴

- 自身のプロデューサー名、プロデューサーレベル、P-ID を表示
- プロデュース中のアイドル（手動指定）や担当アイドルの名前を表示
- 新規プレイヤーを誘導できるボタンの表示
- ゲームの起動状況を検知して自動で Discord に接続・切断（DMM GAMES版が対象）
- ゲーム内部・本体に干渉せず、利用規約に抵触しない安心設計
- バックグラウンドでの常駐動作を想定し、少ないメモリ使用量で動作（約 20 ~ 50 MB）  

## このプロジェクトの目的

DMM GAMES版学園アイドルマスターは Discord の認証済みゲームではないため、アクティビティにはゲーム名しか表示することができません。
また、ゲーム側にもプレイ状況の詳細を Discord に送信する機能は備わっていません。

そこで、このアプリケーションを使用することでゲーム名だけでなくゲームアイコン、PLv や P-ID 、ゲームのダウンロードに誘導するボタンなどをアクティビティに表示させることができます。

<p>
  <img src="screenshots/rpc_before.png" width="360" alt="Before using GkmStatus" align="middle">
  &nbsp;&nbsp;
  <img src="screenshots/rpc_after.png" width="360" alt="After using GkmStatus" align="middle">
</p>

アクティビティにプロデューサーの情報を表示させることで、プロデューサー同士のコミュニケーションの活性化に繋がったり、ゲームのダウンロード誘導ボタンを表示させることで、新規プレイヤーの増加に繋がったりすることを期待します。

## 動作環境

- Windows 10 64-bit / Windows 11 64-bit

> [!NOTE]
> ARM 版 Windows、macOS、Linuxでの動作はサポート対象外です。

## 配布版

Ver.1.2.0以降は、.NET Runtime 10.0を同梱したWindows x64版のみを配布します。Lite版の新規配布は終了します。

### Windows x64版 (`GkmStatus_win-x64_vx.x.x.zip`)

`GkmStatus.exe` 単体で起動でき、.NET Runtime 10.0を別途インストールする必要はありません。Lite版をご利用中の方はVer.1.2.0以降の通常版をダウンロードしてください。設定はそのまま引き継がれます。

## 対応言語

- 日本語 (ja)
- English (en)

## 使い方

1.  [Releases](https://github.com/Wea017net/GkmStatus/releases) から最新のファイルをダウンロードします。
2.  zipファイルを展開します。
3.  フォルダ内の `GkmStatus.exe` を実行します。
4.  ゲームの表示名や自分のプロデューサー情報など、Discord に表示させたい内容を入力します。
5.  接続ボタンを押すと、Discord のアクティビティに入力した内容が表示されます。

> [!NOTE]
> 「Windows によって PC が保護されました」というウィンドウが表示された場合、`詳細情報` をクリックしたあとにウィンドウ下部に表示される `実行` をクリックすることでアプリを起動できます。

> [!TIP]
> 設定 → `gakumas.exeを監視して自動で接続/切断` がオンになっていれば、接続ボタンを押さなくても DMM GAMES版の学マスを起動状況を検知して自動で接続・切断ができます。
（この設定は初回起動時にオンになっています。）
> 
> `システム起動時に実行` , `最小化した状態(システムトレイ内)で起動` , `gakumas.exeを監視して自動で接続/切断` の3つをオンにすることで、手動でアプリを起動・操作することなくステータスの表示・非表示ができるのでおすすめです。

### gakumas.exe の起動・終了検知について

`gakumas.exeを監視して自動で接続/切断` がオンのとき、学マステータスは次の処理だけを行います。

- 3 秒ごとに、Windows の標準 API（.NET の `Process.GetProcessesByName`）で **`gakumas` という名前のプロセスが存在するかどうか** だけを確認します。
- プロセスが見つからない状態から見つかる状態に変わったら Discord に接続し、見つかる状態から見つからない状態に変わったら Discord への表示を一時停止します。
- 確認のために取得したプロセス情報はすぐに破棄し、保存も送信もしません。

> [!IMPORTANT] 
> ゲームに対して、次のことは**一切行いません**。
> - ゲームのメモリの読み取り・書き換え
> - ゲームへのコード（DLL など）の注入やフック
> - ゲームのファイル・セーブデータ・通信内容の読み取りや改変
> - ゲームのサーバーとの通信

PLv やプロデュース中のアイドルなどの表示内容は、ゲームから自動で取得するのではなく、すべてユーザーがアプリに手動で入力する必要があります。
`gakumas.exeを監視して自動で接続/切断` の設定をオフにした場合はプロセスの確認も行わず、接続・切断はすべて手動になります。

### メモリ使用量について

学マステータスはシステムトレイに常駐させたまま使うことを想定し、軽量に動作するよう設計しています。
バックグラウンドでのメモリ使用量は **約 20 ~ 50 MB** です（使用環境により前後します）。

- ブラウザエンジンなどを内蔵せず、Windows 標準の UI（Windows Forms）で動作します。
- 常駐中の主な処理は、上記のプロセス確認と Discord のステータス更新だけです。

現在のメモリ使用量は、設定 → `メモリ使用量を表示` をオンにすると、ウィンドウ下部のステータス欄で確認できます（タスクマネージャーの「メモリ」列と同じ値です）。

## 注意事項

Discord の仕様により、外部リンクボタンの表示は自分で確認することができません。カスタムのボタン設定を使用して確認をしたい場合、他のアカウントからプロフィールを表示する必要があります。

## 利用状況データの収集について

利用状況データの送信は初回起動時に確認し、許可した場合だけ有効になります。送信するのはアプリ起動、手動でのDiscord接続開始、gakumas.exe監視によるDiscord接続開始の各イベント、アプリのバージョン、ランダムなインストールIDのSHA-256ハッシュです。名前、PLv、Discord ID、ゲーム内情報、設定内容は送信しません。送信先は第三者サービスの[TelemetryDeck](https://telemetrydeck.com/privacy/)です。

送信は設定からいつでも停止できます。停止後はローカルのインストールIDを削除し、以後の送信を止めます。既に送信されたデータはTelemetryDeckから自動削除されません。
## 開発者向け

### ビルド方法

1.  Visual Studio 2026 または .NET SDK 10.0 をインストールします。
2.  リポジトリをクローンします。
    ```bash
    git clone https://github.com/Wea017net/GkmStatus.git
    ```
3.  プロジェクトを開き、ビルドを実行します。

## フィードバック / 不具合報告
不具合の報告や機能のリクエストは [Discordサーバー](https://discord.gg/jtWS47JfR7) または [Issues](https://github.com/Wea017net/GkmStatus/issues) にてお気軽にお寄せください。

## ライセンス

このプロジェクトは [MIT License](LICENSE) のもとで公開されています。

## 免責事項

> [!WARNING]
> **本ソフトウェアは自己責任でご利用ください。**  
> 本ソフトウェアの使用に関連して生じたいかなる損害（データの損失、PCの不具合、Discordアカウントへの影響、その他のトラブルなど）についても、作者は一切の責任を負いません。

### このプロジェクトについて

本プロジェクトは『学園アイドルマスター』に関連した**非公式のファンメイドアプリケーション**で、非商用のファン活動として公開されています。

本プロジェクトは株式会社バンダイナムコエンターテインメント、株式会社QualiArts、および関連各社とは **一切関係がなく、また公式に承認・公認されたものではありません。**

『学園アイドルマスター』に関するすべての商標・著作権および関連する権利は株式会社バンダイナムコエンターテインメントおよび各権利者に帰属します。

### 権利者からの要請について

権利者からの要請があった場合、または作者が不適切と判断した場合には、予告なく本プロジェクトの公開・配布を停止することがあります。

### 外部サービスについて

本アプリケーションは Discord の Rich Presence 機能を利用しています。  
Discord 側の仕様変更などにより、予告なく機能が利用できなくなる場合があります。

## 使用ライブラリ・アセット

- **[DiscordRichPresence](https://github.com/Lachee/discord-rpc-csharp)** (Licensed under the [MIT License](https://github.com/Lachee/discord-rpc-csharp/blob/master/LICENSE))
  - Copyright (c) 2021 Lachee
- **[IBM Plex Sans JP](https://fonts.google.com/specimen/IBM+Plex+Sans+JP)** (Licensed under the [SIL Open Font License](https://github.com/Wea017net/GkmStatus/blob/main/GkmStatus/Resources/fonts/IBM_Plex_Sans_JP/OFL.txt), Version 1.1)
  - Copyright © 2017 IBM Corp.
 
## 先駆者様 / 謝辞

先行プロジェクトおよび、UI設計の参考にさせていただいたツール・アプリケーションの制作者に敬意を表します。

- [gakumasRPC](https://github.com/vermilion10/gakumasRPC) - by @vermilion10
- [CustomRP](https://github.com/maximmax42/Discord-CustomRP) - by @maximmax42
