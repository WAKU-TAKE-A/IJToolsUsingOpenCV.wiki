# WK_HuMoments

## 簡単な説明
Huモーメントは、[モーメント不変量](https://en.wikipedia.org/wiki/Image_moment)の一つです。  
本プラグインは、勉強のためOpenCVは使わずに自分で実装しました。

「Match」列は、1行目のHuモーメントとの一致度を示します。「Rotation」列は、1行目との角度の差分です。ともに0に近いほど、一致していることを示しています。

つまり、最初に計算したHuモーメントが比較対象になるのです。

マクロで簡易の形状マッチングを作成してみました。以下の手順で試してみてください。

* [こちら](https://github.com/WAKU-TAKE-A/IJSampleProgram/blob/master/Sample_WK_Humoments.zip)からzipファイルをダウンロードしてください。
* 全て展開します。
* 全てのファイルをImageJで開きます。（テキストも含みます）
* OCV__LoadLibraryを実行します。
* MatchShapes_UsingHuMoments_Macro.txtを実行（Macros -> Run Macro）してください。

