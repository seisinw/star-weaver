# 星を綴る鯨 ｜ The Star Weaver

[![星降る海に浮かぶ一隻の帆船。その上を青い光の鯨が泳ぐ。クリックして作品を開く](media/StarWeaver.jpg)](https://seisinw.github.io/star-weaver/)

**[夜空をひらく](https://seisinw.github.io/star-weaver/)**　·　[22秒の操作デモ](https://github.com/seisinw/star-weaver/releases/download/v1.0.0/StarWeaver-SNS.mp4)　·　[制作レポート](docs/StarWeaver-Report.pdf)　·　[作品一式を保存する](https://github.com/seisinw/star-weaver/releases/download/v1.0.0/StarWeaver-v1.0.0.zip)

夜空をなぞると、指の跡に光が残り、星が音を奏でます。<br>
鯨にひとこと託すと、体をつくる27,065粒の星がほどけて、あなたの書いた言葉に変わります。

## 星空に、ひとこと

1. **空をなぞる**　スマホでは指で、パソコンではマウスを押したまま、空をゆっくりなぞってみてください。触れる場所で音の高さが変わります。
2. **言葉を描く**　「星にことばを託す」から名前や短いメッセージを入れ、「夜空に描く」を押します。空欄のまま進むと「おやすみ」が浮かびます。
3. **星空を贈る**　文字が浮かんだら、右上のカメラでその瞬間をPNG画像に保存できます。「鯨を呼び戻す」で、もう一度空を泳ぎ始めます。

[![星が「お誕生日おめでとう」の文字を描いた夜空](media/birthday.jpg)](https://seisinw.github.io/star-weaver/)

入力できるのは日本語で最大12文字です。絵文字などは複数文字分を使う場合があります。入力した言葉はブラウザの中で描画し、作品から外部に送信しません。**作品のURLを開くと、最初の鯨が現れます。** 言葉を届けたい相手には、保存した画像を送ってください。

音は最初に空に触れると流れます。右上のスピーカーでオン・オフを切り替えられます。パソコンでは `Space` で言葉の入力や鯨の呼び戻し、`M` で音の切り替え、`H` で操作ボタンの表示・非表示ができます。

## 映像とダウンロード

[完成版の7ファイルをまとめてダウンロード（ZIP・約126 MB）](https://github.com/seisinw/star-weaver/releases/download/v1.0.0/StarWeaver-v1.0.0.zip)<br>
解凍して `StarWeaver.html` をブラウザで開くと、オフラインでも遊べます。

| ファイル | 内容 |
| --- | --- |
| [作品本体（HTML）](https://github.com/seisinw/star-weaver/releases/download/v1.0.0/StarWeaver.html) | 画像と音のプログラムを含む、単体で動く保存版 |
| [鑑賞用ムービー（MP4）](https://github.com/seisinw/star-weaver/releases/download/v1.0.0/StarWeaver.mp4) | 「君に、星を。」を描く横型映像。24秒、1920 × 1080 |
| [SNS用デモ（MP4）](https://github.com/seisinw/star-weaver/releases/download/v1.0.0/StarWeaver-SNS.mp4) | 「ありがとう」と入力する操作を縦画面で再現。22秒、1080 × 1920 |
| [横型の表紙（JPG）](media/StarWeaver.jpg) | 1920 × 1080 |
| [縦型の表紙（JPG）](media/StarWeaver-SNS-Cover.jpg) | 1080 × 1920 |
| [QRコード付きの紹介画像（PNG）](media/StarWeaver-Share.png) | 1200 × 1200。スマホで読み取ると作品が開きます |
| [制作記録と作品仕様（PDF・6ページ）](docs/StarWeaver-Report.pdf) | 制作の経緯、鯨の描画、文字への変化、音、公開時の動作確認 |

## 鯨が言葉になるまで

鯨の体とひれに24,400粒、腹のひだに2,665粒の星を並べました。言葉を受け取ると、画面の外で文字を一度描き、文字の形に沿って星の行き先を決めます。海の上を泳いでいた星が、今度は文字の輪郭に集まります。

公開版のソースは [index.html](index.html) にまとまっています。描画には Canvas 2D、音には Web Audio API を使用。背景画像もHTMLに埋め込んであり、ビルドや外部ライブラリは不要です。

[初版の配布ページ](https://github.com/seisinw/star-weaver/releases/tag/v1.0.0)　·　[もう一度、夜空をひらく](https://seisinw.github.io/star-weaver/)
