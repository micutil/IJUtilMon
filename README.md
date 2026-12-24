# IJUtilMon

IJUtilMonは、IchigoJam実機の画面をパソコンに表示し、同じウインドウから操作するためのアプリです。シリアル接続と通信ログを左側に、モニターを右側に配置しています。

## ダウンロード

配布ファイルは [GitHub Releases](https://github.com/micutil/IJUtilMon/releases) の各バージョンの「Assets」から取得できます。

| 環境 | 配布ファイル | 起動方法 |
| --- | --- | --- |
| macOS（Apple Silicon） | `IJUtilMon-…-macOS-arm64.dmg` | DMGを開き、IJUtilMonを「アプリケーション」にドラッグします。 |
| macOS（Apple Silicon、ZIP版） | `IJUtilMon-…-macOS-arm64.zip` | ZIPを展開し、`IJUtilMon.app` を開きます。 |
| Windows（x64） | `IJUtilMon-…-Windows-x64-Setup.exe` | インストーラーを開きます。デスクトップショートカットは既定で作成されます。 |
| Windows（x64、ZIP版） | `IJUtilMon-…-Windows-x64.zip` | ZIPをすべて展開し、フォルダ内の `IJUtilMon.exe` を開きます。 |
| Linux（x64） | `IJUtilMon-…-Linux-x64.tar.gz` | 展開して `./IJUtilMon` を実行します（アイコン登録は `./install-desktop.sh`）。 |
| Linux（ARM64 / Raspberry Pi 64bit等） | `IJUtilMon-…-Linux-arm64.tar.gz` | 展開して `./IJUtilMon` を実行します（アイコン登録は `./install-desktop.sh`）。 |
| Linux（ARM 32bit / Raspberry Pi 32bit等） | `IJUtilMon-…-Linux-armhf.tar.gz` | 展開して `./IJUtilMon` を実行します（アイコン登録は `./install-desktop.sh`）。 |

GitHub Releasesは配布ファイルのダウンロード先です。OSのセキュリティ設定は有効なままご利用ください。

### 初回起動時のセキュリティ警告について
本アプリの配布バイナリは、コード署名（Apple 公証 / Microsoft 署名）を行っていないため、初回起動時に OS から警告が表示される場合があります。

- **macOS**：「開発元を確認できないため開けません」と表示された場合は、一度「キャンセル／完了」で閉じたあと、**「システム設定」→「プライバシーとセキュリティ」** の下部にある **「このまま開く」** をクリックしてください。
  - ※ それでも開けない場合、ターミナルで `xattr -cr "/Applications/IJUtilMon.app"` を実行すると起動できます。
- **Windows**：「Windows によって PC が保護されました（SmartScreen）」と表示された場合は、**「詳細情報」** → **「実行」** をクリックしてください。

## 使い方

1. IchigoJamをシリアル接続し、IJUtilMonを起動します。
2. 左側の接続先とボーレートを選び、「接続」を押します。
3. 右側のモニターで画面を確認します。モニターをクリックすると、キーボード入力や貼り付けが使えます。
4. IJUtilitiesを使っていた場合は、環境設定の「IJUtilitiesの設定を読み込む…」で共通設定を取り込めます。

同梱の `IJUtilities_App` または `IJUtilities_App.exe` は、オプションのAppエミュレーター用です。見つからない場合は、環境設定で展開先の実行ファイルを選択してください。

### UTF-8文字を含むプログラムの貼り付け（MisoJam / GochuJam / SpiceJam向け）
日本語（漢字・ひらがな・カタカナ）・ハングル・多言語文字などの UTF-8 文字を含むプログラムを転送する場合は、通常の貼り付け（`Cmd+V` / `Ctrl+V`）ではなく、メニューバーの **「編集」→「UTF-8 ペースト (Miso/Gochu/SpiceJam)」** を使用してください（ver 1.0.3〜）。

- 通常の「ペースト」は従来通り標準 IchigoJam 向けの 1バイト文字変換（ASCII＋半角カナ）として動作します。
- 「UTF-8 ペースト」を使うと、クリップボードのテキストを UTF-8 バイト列のままシリアル送信します（事前に実機側を ASCII 入力モード `?"MJ IM0"` にしてから実行するとコマンドや行番号が変換されずに確実に入力できます）。

## ライセンスと免責

IJUtilMon本体はMicono Utilitiesの著作物です。このリポジトリではビルド済みアプリと配布資料を提供します。利用条件と免責は [LICENSE.txt](LICENSE.txt)、同梱素材とコンポーネントの表記は [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) をご覧ください。
