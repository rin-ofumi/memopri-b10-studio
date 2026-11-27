# MEP-B10 ラベルスタジオ

カシオのラベルプリンター **memopri（メモプリ）MEP-B10** に、ブラウザから Bluetooth で直接印刷する非公式の Web アプリです。
HTML ファイル 1 つだけで動き、インストールやサーバーは要りません。

> An unofficial single-file web app that prints to the CASIO memopri MEP-B10 label printer over Bluetooth (Web Serial API).

**▶ アプリを開く：https://rin-ofumi.github.io/memopri-b10-studio/**

## できること

- **テキスト**：改行した数だけ行になります。行数の上限はありません。
  - 文字の大きさは自動（行数に合わせる）か、ドット数で指定
  - 横の揃え（左・中央・右）と縦の位置（上付け・中央・下付け）
  - 太字、斜体、下線、白黒反転、文字間隔、行間、フォント選択
- **手書き**：プレビューの上にマウス・タッチ・ペンで直接描けます。描画エリアの長さを指定でき、元に戻す・消しゴムもあります。
- **QR コード**：日本語にも対応。テキストや手書きと組み合わせられます。
  - 配置は「左端」「右端」「自由な位置」から選択
  - プレビュー上でドラッグして位置を決められます
- **プレビュー**：200dpi のドット単位で、印刷される内容をそのまま表示します。
- **設定の記憶**：フォントや余白などの設定をブラウザに保存し、次回も使います。
- **開発者向け機能**：通信ログ、1 コマンドずつの診断、16 進数の手動送信、送信データの保存。

## 動作環境

| 端末 | 動作 |
|---|---|
| Windows / Mac / Linux の Chrome・Edge | ✅ 動作確認済み（Windows 11 ＋ Chrome） |
| Android の Chrome | ✅ 動作確認済み（Pixel 10 ＋ Android 17 ＋ Chrome 158） |
| iPhone / iPad | ❌ 使えません |

- **ブラウザ**：Web Serial API に対応した Chrome または Edge が必要です。Bluetooth で直接つなぐ機能（RFCOMM）は、パソコン版では Chrome 117 以降で使えます。
- **Android**：Chrome が Web Serial と Bluetooth 経由のシリアル通信に対応しています。古い Chrome では使えないことがあるので、最新版にしてお使いください。
- **iPhone / iPad**：iOS・iPadOS のブラウザはすべて WebKit で動いていて、WebKit が Web Serial API に対応していないため使えません。Firefox と Safari も同じ理由で使えません。
- **プリンター**：CASIO memopri MEP-B10。あらかじめ端末とペアリングしておいてください。
- **インターネット接続**：QR コードを作るときだけ必要です。QR ライブラリを CDN から読み込みます。

## 使い方

1. OS の Bluetooth 設定で MEP-B10 をペアリングします。
2. Chrome か Edge でアプリを開きます。
   - 公開ページ：https://rin-ofumi.github.io/memopri-b10-studio/
   - ダウンロードした `index.html` をそのまま開いても動きます。
3. 右上の **「Bluetoothで接続」** を押し、一覧から MEP-B10 を選びます。
4. 文字・手書き・QR を入れ、プレビューで確認してから **「印刷」** を押します。

印刷位置が上下にずれる場合は、「開発者向け」→「上下位置の補正」で調整してください（8 ドットで約 1mm）。

## 通信の仕組み（わかっている範囲）

プリンターのプロトコルは公開されていません。このアプリは、後述の MEP-F10（Wi-Fi モデル）向けの作例と、MEP-B10 の実機で観察した応答をもとに作っています。

| 手順 | 送信 | MEP-B10 の応答 |
|---|---|---|
| 照会 | `1B 49` → `05` → `06` | `06` → `02 80 04 00 …` → `04` |
| 照会 | `1B 46` → `05` → `06` | `06` → `02 80 04 00 …` → `04` |
| パラメータ | `1B 50` ＋ 16 バイトのヘッダー | `06` ／ `06` |
| 画像データ | `1B 56` ＋ 512 バイトずつ | 各 `06`（最後の分は印刷が終わってから返る） |
| 印刷 | `1B 42` | `06` |

- **ヘッダー**：`02 80 0C 00 00 00 [余白] [濃度0-4] 80 00 [行数 16bit LE] [バイト数 16bit LE] 00 00`
- **画像**：1 行 = ヘッド 128 ドット = 16 バイト。先頭バイトの最上位ビットが上端、1 が黒です。データは 512 バイト単位になるよう 0 で埋めます。
- **MEP-F10 との違い**：MEP-F10 の初期化コマンド `1B 5A` には、MEP-B10 は応答しません。また、次の応答を送る前に前の応答が返ってくるのを待たないと、MEP-B10 は途中で止まります。

## 注意事項

- **非公式のソフトウェアです。** カシオ計算機株式会社とは関係がなく、同社による確認や保証もありません。
- プロトコルは推測にもとづいています。予期しない動作（テープの空送りなど）が起きる可能性があるので、自己責任でお使いください。暴走を防ぐため、ラベルの最大長は初期設定で 300mm に制限しています。
- 「CASIO」「memopri」「メモプリ」は、カシオ計算機株式会社の商標または登録商標です。

## 参考にした情報

プロトコルの理解には、MEP-F10 向けの次の公開作例を参考にしました。コードは流用していません。

- [ikegam/memopri](https://github.com/ikegam/memopri)（Ruby）
- [marcan/memopri.py（Gist）](https://gist.github.com/marcan/6ea02bc0daf8dcb4acc74024a4df21b8)（Python）
- [aose/memopri-slackbot](https://github.com/aose/memopri-slackbot)（Python）

## 使用しているライブラリ

- [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator)（Kazuhiko Arase、MIT License）：cdnjs から読み込んで使っています。

## 開発について

このアプリのコードと README は、Anthropic の AI アシスタント [Claude](https://claude.ai)（Claude Code）を使って作りました。仕様の検討、MEP-B10 実機での動作確認、公開は作者が行っています。

## ライセンス

[MIT License](LICENSE) © 2026 [rin-ofumi](https://github.com/rin-ofumi)
