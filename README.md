<p align="center"><img src="images/title.png" alt="EtherCAT EEPROMエディタ" width="640"></p>

<p align="center">
  <b>EtherCATスレーブのEEPROMデータを、画面で見ながら作成・編集できるWindows用ソフトです。</b>
</p>

<p align="center">
  <a href="https://github.com/ArtifactNoise/EtherCAT_EEPROM_Editor/releases"><b>ダウンロード</b></a> ・
  <a href="#使い方">使い方</a> ・
  <a href="#機能">機能</a> ・
  <a href="#困ったとき">困ったとき</a> ・
  <a href="#免責事項">免責事項</a> ・
  <a href="https://www.artifactnoise.com">ArtifactNoise合同会社</a>
</p>

![設定画面](images/setting.png)

デバイス名や変数を入力するだけで、EEPROMのバイナリ（SII）と、マスターに登録するESI（XML）を一緒に作れます。過去に作ったファイルも、読み込んで変更できます。

- **対応チップ:** LAN9252 / LAN9253 / LAN9254 / LAN9255 / XMC4800
- **動作環境:** Windows 10 / 11（64bit）
- **インストール不要:** exeを起動するだけで使えます

> [!NOTE]
> 実機のEEPROMへ書き込む機能はありません。作成したファイルを、ROMライターやEtherCATマスターの機能で書き込んでください。

## ダウンロード

1. [Releases](https://github.com/ArtifactNoise/EtherCAT_EEPROM_Editor/releases) から、`EtherCAT_EEPROM_Editor-v….zip` をダウンロードします。
2. ZIPをすべて展開します。
3. `EtherCAT_EEPROM_Editor.exe` をダブルクリックします。

デジタル署名が無いため、初回に「WindowsによってPCが保護されました」と表示されることがあります。起動する前に、次の方法で配布したものと同じファイルか確認できます。

<details>
<summary>ファイルの確認方法（SHA-256）</summary>

exeのあるフォルダでPowerShellを開き、次を実行します。

```powershell
Get-FileHash .\EtherCAT_EEPROM_Editor.exe
```

表示された値が、[Releases](https://github.com/ArtifactNoise/EtherCAT_EEPROM_Editor/releases) に載っているexeの値と同じか見比べてください。大文字と小文字の違いは関係ありません。

</details>

## 使い方

### 1. 新しく作るか、過去のファイルを開く

![開始画面](images/home.png)

- **新しく作る:** チップ、マイコンとの接続方法、構成を選びます。必要な初期設定が入った状態から始められます。
- **過去のファイルを変更する:** `.bin`、`.hex`、`.xml`（ESI）を画面にドロップします。

### 2. 内容を編集する

デバイス名、ベンダーID、製品コードなどを入れ、マスターとやり取りする変数を追加します。変数は、名前と型を選ぶだけです。

### 3. 点検結果を確認して保存する

入力中に、設定の誤りやEEPROMの容量オーバーなどを自動で点検します。画面右の **点検結果** にエラーが無いことを確認し、`.bin` と `.xml` をセットで保存してください。

| 保存できるファイル | 使いみち |
|---|---|
| バイナリ `.bin` | EEPROMに書き込むデータ |
| ESI `.xml` | TwinCATなどのマスターに登録する、スレーブの説明ファイル |
| Intel HEX `.hex` | `.bin` と同じ内容。HEX形式を使うROMライター用 |
| C配列 `.c` | `.bin` と同じ内容。EEPROMをマイコン側でエミュレーションするとき用 |
| PDO構造体 `.h` | 設定した変数を、マイコンのプログラムで読み書きするための定義 |

### 4. EEPROMに書き込む

- **外付けEEPROMの場合（LAN9252〜LAN9255）:** ROMライターか、EtherCATマスターのEEPROM書き込み機能で `.bin` を書き込みます。その後、スレーブの電源を入れ直します。
- **マイコン側でエミュレーションする場合（XMC4800など）:** `.c` の配列か `.bin` を、ファームウェアに組み込みます。
- **TwinCAT 3に登録する場合:** `.xml` をESI用フォルダーに入れます。標準の場所は `C:\TwinCAT\3.1\Config\Io\EtherCAT` です（バージョンや設定によって変わります）。

> [!WARNING]
> 書き込む前に、今EEPROMに入っているデータを読み出して保管してください。元に戻せるようになります。

詳しい説明は、ソフト右上の **HELP** で見られます。

## 機能

### 変えた場所がひと目で分かる

読み込んだバイナリと違う部分に色が付きます。意図しない変更が無いか、保存する前に確かめられます。

![バイナリの比較](images/diff.png)

### ESI（XML）やCのコードを、保存前に見られる

![ESIの表示](images/xml.png)

### 会社名とロゴを入れられる

PNGやJPGなどの画像を選ぶと、ESIの規格に合わせて16×14ピクセルに変換します。過去のESIからも取り込めます。

### 標準版と有料版

| 機能 | 標準 | 有料版 |
|---|:---:|:---:|
| 新規作成・過去のファイルの編集 | ○ | ○ |
| 入出力の変数、会社名・ロゴ、DC同期の選択 | ○ | ○ |
| 点検、バイナリ・XML・Cの表示と保存 | ○ | ○ |
| PDO・PDI・SyncManager・FMMUの詳細編集 | － | ○ |
| CoE・FoEの設定 | － | ○ |
| オブジェクト辞書の作成 | － | ○ |
| CiA 402（モータードライブ）の設定 | － | ○ |
| DC同期の詳細編集 | － | ○ |

## 詳細設定（有料版）

ライセンスファイル `license.lic` をexeと同じフォルダに置くと、画面上の **詳細設定** が使えるようになります。購入については [ArtifactNoise合同会社](https://www.artifactnoise.com) へお問い合わせください。

### オブジェクト辞書

よく使われるオブジェクトを、一覧から選んで追加できます。定番の構成をまとめて入れることも、独自の項目を作ることもできます。

![オブジェクト辞書](images/od.png)

### CiA 402（モータードライブ）

モーターの種類と運転モードを選ぶと、必要な変数とオブジェクトが自動で入ります。

![CiA 402](images/cia.png)

### SyncManager・FMMU

通信に使うメモリ領域を、直接編集できます。

![SyncManagerとFMMU](images/sm.png)

> [!NOTE]
> CoE、FoE、オブジェクト辞書、CiA 402は、同じ内容をマイコンのファームウェアにも実装する必要があります。

## 困ったとき

| 症状 | 確認すること |
|---|---|
| 「アプリに接続できません」と出る | ソフトが終了しています。exeをもう一度起動してください。編集中のウィンドウを残しておくと、そのまま続けられます |
| 保存ボタンが押せない | 赤い入力欄か、点検結果のエラーを直します |
| 「使えない文字があります」と出る | デバイス名や変数名の日本語を、半角英数字に変えます |
| マスターで別のデバイスや不明なデバイスになる | EEPROMとESIの、ベンダーID・製品コード・リビジョンが同じか確認します |
| ベンダーIDの注意が出る | 製品には、ETG（EtherCAT Technology Group）から割り当てられたIDが必要です |

不具合や要望は [Issues](https://github.com/ArtifactNoise/EtherCAT_EEPROM_Editor/issues) へお寄せください。`license.lic` や、公開できない設計データは載せないでください。安全上の問題は、公開せずに [SECURITY.txt](SECURITY.txt) の方法でお知らせください。

## 通信とデータの扱い

- 編集した内容を、このソフトが外部へ送ることはありません。
- 画面の表示には、PCの中だけで使う通信（`127.0.0.1`、通常は8252番）を使います。他のPCからは接続できません。
- 画面はMicrosoft Edgeで開きます。Edgeが無い場合は、普段お使いのブラウザで開きます。
- 削除するときは、ソフトを終了してフォルダごと消します。

## 免責事項

本ソフトは現状のまま提供します。作成したファイルの正しさや、機器での動作は保証しません。

**本ソフトの使用によって生じた損害（機器の故障や誤動作、データの消失、事故、業務の停止など）について、当社は一切の責任を負いません。** 法令により責任を免除できない場合を除きます。内容の確認、元のデータの保管、実機への書き込みは、使用する方の責任で行ってください。

全文は [LICENSE.txt](LICENSE.txt) の「4. 免責」をご覧ください。

## ライセンス

- [LICENSE.txt](LICENSE.txt) … 利用規約。作成したファイルは、製品への組み込みを含めて自由に使えます。ソフトの再配布には許可が必要です
- [THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt) … 使用しているソフトウェアのライセンス
- [CHANGELOG.txt](CHANGELOG.txt) … 変更履歴

## 提供

EtherCATの事なら、**ArtifactNoise合同会社**　<https://www.artifactnoise.com>

---

<sub>EtherCATは、ドイツBeckhoff Automation GmbHによりライセンスされた特許取得済み技術であり、登録商標です。その他の製品名は、各社の商標または登録商標です。</sub>
