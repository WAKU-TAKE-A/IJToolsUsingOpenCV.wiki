# WK_HuMoments

## 簡単な説明
Huモーメントは、[モーメント不変量](https://en.wikipedia.org/wiki/Image_moment)の一つです。  
本プラグインは、勉強のためOpenCVは使わずに自分で実装しました。

Huモーメントの値以外に、一致度を表す「Match」や角度を表す「Rotation」を表示します。

ResultTableがリセットされた状態で、最初に計算したHuモーメントが参照データになります。

「Match」列は、1行目の参照データとの一致度を示します。「Rotation」列は、1行目の参照データとの差分を示しています。  
ともに0に近いほど、一致していることを示しています。

## サンプル
マクロで簡易の形状マッチングを作成してみました。以下の手順で試してみてください。

* [こちら](https://github.com/WAKU-TAKE-A/IJSampleProgram/blob/master/Sample_WK_Humoments.zip)からzipファイルをダウンロードしてください。
* 全て展開します。
* 全てのファイルをImageJで開きます。（テキストも含みます）
* OCV__LoadLibraryを実行します。
* MatchShapes_UsingHuMoments_Macro.txtを実行（Macros -> Run Macro）してください。

