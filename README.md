<img src="assets/PixViewerR.png" width="64" alt="PixViewerR アイコン">

# PixViewerR　<sub><sup>[👏 Web拍手を送る](https://script.google.com/macros/s/AKfycbwu87NOfI1D063CgzvcfWmPQ9T2pOKdOXh_JVX5nop_zGRQxTA-IVnkT5i3uCxl1rCQSg/exec?app=UGl4Vmlld2VyUg)</sup></sub>

画像フォルダーや漫画の書庫を開き、サムネイルで探して見開きで読める Windows 向けのポータブルビューアです。

**[本体をダウンロード](https://github.com/mezon-web/PixViewerR-Releases/releases/download/v0.70.0/PixViewerR-v0.70.0-win-x64.7z)**　｜　v0.70.0・Windows x64・7z・約13.6 MB

<sup>[操作ガイド](docs/usage.md)　｜　[検証結果](docs/verification/v0.70.0.md)　｜　[更新内容](https://github.com/mezon-web/PixViewerR-Releases/releases/tag/v0.70.0)　｜　[変更履歴](CHANGELOG.md)　｜　[リリース一覧](https://github.com/mezon-web/PixViewerR-Releases/releases)　｜　[SHA-256](https://github.com/mezon-web/PixViewerR-Releases/releases/download/v0.70.0/PixViewerR-v0.70.0-win-x64.7z.sha256)</sup>

[.NET 10 Desktop Runtime x64](https://dotnet.microsoft.com/ja-jp/download/dotnet/10.0) の **10.0.12以降の10.0系** が必要です。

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

## 起動方法

1. Windows x64 に [.NET 10 Desktop Runtime（x64）](https://dotnet.microsoft.com/ja-jp/download/dotnet/10.0) の 10.0.12 以降の 10.0 系を用意します。
2. [7z ファイル](https://github.com/mezon-web/PixViewerR-Releases/releases/download/v0.70.0/PixViewerR-v0.70.0-win-x64.7z)をダウンロードし、[7-Zip](https://www.7-zip.org/) などで書き込み可能なフォルダーに全体を展開します。
3. `PixViewerR.exe` を起動して、フォルダーや書庫をドロップします。F1 でヘルプが開きます。

## 設定と更新

インストール不要のポータブル版です。設定・履歴・ブックマークを引き継ぐには、アプリを終了し、旧版の `UserData` をバックアップしてから、新しい `PixViewerR.exe` の隣へフォルダーごとコピーしてください。

[操作ガイド](docs/usage.md) · [第三者ソフトウェアとライセンス](THIRD-PARTY-NOTICES.md)

## クレジット

開発・発行　Mezon-R　｜　© 2026 Mezon-R

---

**[Mezon-R 総合カタログ](https://github.com/mezon-web)**　ほかのゲームやWindowsアプリを画像付きで紹介しています。
