# OCV_WarpAffine

## 簡単な説明
2×3行列でアフィン変換します。

dst(x,y) = src(M<sub>11</sub>x + M<sub>12</sub>y + M<sub>13</sub>, M<sub>21</sub>x + M<sub>22</sub>y + M<sub>23</sub>)

関連するプラグインとしては、

* OCV_GetAffineTransform
 - 3 組の対応する点からアフィン変換を計算します。
* OCV_GetRotationMatrix2D
 - 2Dの回転のアフィン行列を計算します。
* OCV_InvertAffineTransform
 - アフィン変換を反転します。

## サンプル
マクロで簡易の形状マッチングを作成してみました。以下の手順で試してみてください。

* [こちら](https://github.com/WAKU-TAKE-A/IJSampleProgram/blob/master/Sample_WK_Humoments.zip)からzipファイルをダウンロードしてください。
* 全て展開します。
* 全てのファイルをImageJで開きます。（テキストも含みます）
* OCV__LoadLibraryを実行します。
* MatchShapes_UsingHuMoments_Macro.txtを実行（Macros -> Run Macro）してください。
