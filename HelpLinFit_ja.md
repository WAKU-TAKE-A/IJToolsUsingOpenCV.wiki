# WK_RoiMan_LinearFitting

## 簡単な説明
RoiManagerに登録されているROIから座標を抽出し、最小二乗法を使って直線（傾きとY切片）を導出します。

## サンプル
以下の手順で試してみてください。

* [こちら](https://github.com/WAKU-TAKE-A/IJSampleProgram/blob/master/Sample_WK_RoiMan_LinearFitting.zip)からzipファイルをダウンロードしてください。
* 全て展開します。
* 全てのファイルをImageJで開きます。（テキストも含みます）
* OCV__LoadLibraryを実行します。
* RoiMan_LinearFitting_Macro.txtを実行（Macros -> Run Macro）してください。

「Analyze ⇒ Tools ⇒ Save XY Coordinates」で座標を抽出し、統計解析Rのlsfit()で検算してみました。  
以下は統計解析Rでの出力です。

|Intercept|X|
|:--:|:--:|
|3.800000e+01|4.900502e-16|
|-620.22207|7.82649|
|4235.72500|-15.15677|
|340.50591729|0.07860645|
