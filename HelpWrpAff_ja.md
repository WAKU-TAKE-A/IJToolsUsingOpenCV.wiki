# OCV_WarpAffine

## 簡単な説明
計算で導出した、もしくはファイルから読み込んだ2×3行列でアフィン変換します。

dst(x,y) = src(M<sub>11</sub>x + M<sub>12</sub>y + M<sub>13</sub>, M<sub>21</sub>x + M<sub>22</sub>y + M<sub>23</sub>)

関連するプラグインとしては、

* OCV_GetAffineTransform
 - 3組の対応する点からアフィン変換を計算します。
* OCV_GetRotationMatrix2D
 - 2Dの回転のアフィン行列を計算します。
* OCV_InvertAffineTransform
 - アフィン変換を反転します。

## サンプル
サンプルマクロを用意しました。以下の手順で試してください。  
OCV_WarpAffineやOCV_InvertAffineTransformは、ResultsTableのデータを文字列として読み込み数値に変換します。  
その際"や'がある場合は無視します。

* [こちら](https://github.com/WAKU-TAKE-A/IJSampleProgram/blob/master/Sample_Affine.zip)からzipファイルをダウンロードしてください。
* 全て展開します。
* src.pngとRoiSet.zipとAffine_Macro.txtを開きます。
* OCV__LoadLibraryを実行します。
* Affine_Macro.txtを実行（Macros -> Run Macro）してください。
