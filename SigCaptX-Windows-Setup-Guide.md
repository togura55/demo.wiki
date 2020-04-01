**概要：**  
SigCaptXのWindows 実行環境をセットアップする方法を解説します。  
  
**環境：**  
ここでは、以下のソース、ツール、環境にて実行するものとします。  
OS: Windows 10 Enterprise X64 JA, バージョン 1909  
SDK: Signature-SDK-Windows-4.5.5  
デバイス: Wacom Signpad STU-540  
ブラウザ： Google Chrome 80.0.3987.149  
  
**準備：**  
SigCaptXライブラリインストーラーを入手します。以下のページの"Download Signature SDK for Windows Desktop"リンクからダウンロードできます。ダウンロードしたzipファイルは解凍しておきます。ダウンロードサイトには Wacom ID (取得無料）によるログインが必要です。  
https://developer.wacom.com/ja-jp/developer-dashboard/downloads#for-signature  
  
SigCaptXのサンプルソースコードを入手します。サンプルコードとSigCaptXドキュメント類は、以下のリンク先からダウンロードできます。以下のWebページの"Signature Library - Windows - SigCaptX - Samples"リンクから辿れるHTML/JavaScriptサンプルコードをダウンロードしてください。  
https://developer-docs.wacom.com/display/DevDocs/Signature+Library+-+Windows+-+SigCaptX  
注意：2020年3月現在では、サンプルコードはGitHubリポジトリに置かれています。ログインするためには自身のGitHubアカウントが必要です。  
  
**実行環境の構築：**  
1. プロジェクトの作成 Eclipseのメニューから[ファイル]-[新規]-[Javaプロジェクト]を選択し、プロジェクトを作成します。ここではプロジェクト名を"DemoButtons"とします。  
1. ソースコード、ライブラリの配置 作成したプロジェクト下の"src"ディレクトリにSTU-SDKのサンプルコードDemoButtonsのソースコードを配置します。 [STU SDK解凍ディレクトリ]\Wacom STU SDK\Java\samples\DemoButtons\DemoButtons.java　ファイルを [Eclipseデフォルトプロジェクトロケーション]\DemoButtons\src　下にコピーします。  
1. 次にビルド時に使用するJARファイルを指定します。[パッケージエクスプローラ]内の"DemoButtons"を選択した状態で、メニューの[実行]-[実行構成]を選択します。[クラスパス]タブを選択し、[ユーザーエントリ]ツリー下の"DemoButtons"を選択した状態で、右ペイン上の[外部JARの追加]ボタンをクリックします。[STU SDK解凍ディレクトリ]\Wacom STU SDK\Java\jar\x64\wgssSTU.jarファイルを選択し追加します。  
1. 次に、アプリケーションの実行のためのDLLを配置します。ここでは作業ディレクトリにSTU-SDKのDLLをコピーすることにします。作業ディレクトリは".classpath"ファイルや".project"ファイルがある[Eclipseデフォルトプロジェクトロケーション]\DemoButtonsフォルダです。作業ディレクトリの直下に[STU SDK解凍ディレクトリ]\Wacom STU SDK\Java\jar\x64\wgssSTU.dllファイルをコピーします。  
1. ビルドと実行 以上の配置が終了したら、メニューの[実行]-[実行]-[Javaアプリケーション]を選択し、アプリケーションが起動するか確認します。  
1. エラーメッセージ無くアプリケーションが起動されることが確認できたら、STUサインパッドをPCのUSBポートに接続して、起動したアプリケーションの”Get Signature”ボタンをクリックしてサインウィンドウがPC画面とサインパッドLCD上に表示されることを確認してください。表示されていれば正常にビルドされ動作していることになります。    
  
**関連情報：**  
