**概要:**  
WILL SDK for documents Android版で提供されているサンプルコード"BaXterSDKExample"のビルドと実行方法について解説する。

**手順:**  
- Windows上でAndroid Studioを使う。（Android Studio 2.3.3を使用）
- [Import Project]で、サンプルコードBaXterSDKExampleのトップディレクトリを指定して読み込む
- EmulatorはNexus 5X API 27を指定
- [Build] - [Rebuild Project]でサンプルコードのビルドを実行
- [Tool]-[Android]-[Android Device Monitor]でADMツールを実行し、[File Explorer]タブをクリックし、デバイス上の"SD Card"にテストで使用するXMPデータを含んだPDFファイルを転送する。
- [Run] - [Run]（または- [Debug]）でサンプルアプリをEmulator上で実行する。
- アプリUI上の[Open Documents]をクリックし、転送したPDFファイルを指定する。 
- PDFファイルから読み出されたXMPデータが表示される。

**環境:**  
OS: Windows 10 version 1703  
IDE: Android Studio 2.3.3  
SDK: WILL-SDK-Documents-Android-1.1.1  