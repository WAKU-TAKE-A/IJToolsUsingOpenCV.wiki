# OCVが先頭に付くライブラリ

## 簡単な説明
OCV_と付くプラグインは、最初にOCV__LoadLibraryを実行しopencv_java***.dllをロードすることが必要になります。

各プラグインのパラメータは、OpenCVの関数の引数に準拠しています。  
[OpenCVのサイトのドキュメント](http://docs.opencv.org/3.1.0/)を参考にしてください。

以下はバイラテラルフィルタの例です。<br>
（左がOpenCVのサイトのドキュメント、右がImageJのプラグインのダイアログです）

![MyPicture](https://github.com/WAKU-TAKE-A/IJToolsUsingOpenCV/wiki/img/ex_img_bilateralFilter.jpg)

場合によっては、「プレビュー」、「ROIマネージャへのROIの追加」、「結果のテーブルの更新」などの可否を指定できる場合もあります。
