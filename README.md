<img src="assets/PixViewerR.png" width="64" alt="PixViewerR アイコン">

# PixViewerR

画像フォルダーや漫画の書庫を開き、サムネイルで探して見開きで読める Windows 向けのポータブルビューアです。

開発・発行　Mezon-R　© 2026 Mezon-R

**[最新版をダウンロード（v0.70.0・Windows x64・7z・13.6 MB）](https://github.com/mezon-web/PixViewerR-Releases/releases/download/v0.70.0/PixViewerR-v0.70.0-win-x64.7z)**

[SHA-256](https://github.com/mezon-web/PixViewerR-Releases/releases/download/v0.70.0/PixViewerR-v0.70.0-win-x64.7z.sha256) · [更新履歴](CHANGELOG.md) · [検証結果](docs/verification/v0.70.0.md) · [過去のリリース](https://github.com/mezon-web/PixViewerR-Releases/releases)

![フォルダーを開いたときのサムネイル一覧](assets/main.png)

## 主な機能

- **タブとブックマーク**　複数のフォルダーや書庫を開いたまま切り替えられます。閲覧履歴から読みかけのページに戻れます。
- **ページ表示**　単ページ、見開き、分割を切り替えられます。左右の綴じ方向やページ送り、拡大率、画像フィルターも調整できます。
- **ファイル名検索**　Ctrl+F で検索ペインを開き、対象フォルダーや除外ワードを指定できます。正規表現やワイルドカードにも対応しています。
- **ファイル整理**　画像を確認しながら新しいフォルダーを作成したり、名前を変えたりできます。

![CBZ 書庫の見開き表示](assets/viewer.png)

<details>
<summary>検索画面と設定画面を見る</summary>

![ファイル名で検索した結果](assets/search.png)

![一般設定](assets/settings.png)

</details>

## 対応形式

| 種類 | 拡張子 |
| --- | --- |
| 画像 | JPG、JPEG、PNG、BMP、GIF、WebP、TIF、TIFF、AVIF、HEIC、HEIF、JXL、PSD |
| 書庫など | ZIP、CBZ、EPUB、RAR、CBR、7z、CB7、TAR、CBT |

形式や圧縮方法によっては開けないファイルがあります。

## はじめて使うとき

1. Windows x64 に [.NET 10 Desktop Runtime（x64）](https://dotnet.microsoft.com/ja-jp/download/dotnet/10.0) の 10.0.12 以降の 10.0 系を用意します。
2. [7z ファイル](https://github.com/mezon-web/PixViewerR-Releases/releases/download/v0.70.0/PixViewerR-v0.70.0-win-x64.7z)をダウンロードし、[7-Zip](https://www.7-zip.org/) などで書き込み可能なフォルダーに全体を展開します。
3. `PixViewerR.exe` を起動して、フォルダーや書庫をドロップします。F1 でヘルプが開きます。

アプリ本体のインストールは不要です。設定・履歴・ブックマークは EXE の隣の `UserData` に保存されます。更新するときはアプリを閉じ、`UserData` をバックアップしてから新しい展開先にフォルダーごとコピーしてください。

[操作ガイド](docs/usage.md) · [第三者ソフトウェアとライセンス](THIRD-PARTY-NOTICES.md)
