# ImageJからOpenCVを利用する方法について Part2

今回は以下のOpenCV関数のサンプルプログラムを作成しました。ImageJの標準では利用できない機能だと思います。

* convexHull()
  - 点集合に対する凸包を求めます
* fitEllipse()
  - 点集合に対して最もフィットする楕円を求めます
* minAreaRect()
  - 点集合を囲む（回転を含む）最小の矩形領域を求めます
* minEnclosingCircle()
  - 点集合を囲む最小外接円を求めます

詳しくは、動画をご覧ください。（下のGIF画像はダイジェスト版です）

[![MyVideo](https://github.com/WAKU-TAKE-A/IJToolsUsingOpenCV/wiki/img/How_to_use_OpenCV_from_ImageJ_part2.gif)](https://youtu.be/eEgV6jvVV0c)  
(https://youtu.be/eEgV6jvVV0c)

サンプルプログラムとサンプル画像は以下にあります。

## サンプルプログラム
* [[OCV_ConvexHull.java|https://github.com/WAKU-TAKE-A/IJToolsUsingOpenCV/blob/master/OCV_ConvexHull.java]] 
* [[OCV_FitEllipse.java|https://github.com/WAKU-TAKE-A/IJToolsUsingOpenCV/blob/master/OCV_FitEllipse.java]] 
* [[OCV_MinAreaRect.java|https://github.com/WAKU-TAKE-A/IJToolsUsingOpenCV/blob/master/OCV_MinAreaRect.java]] 
* [[OCV_MinEnclosingCircle.java|https://github.com/WAKU-TAKE-A/IJToolsUsingOpenCV/blob/master/OCV_MinEnclosingCircle.java]] 
* [[OCV__LoadLibrary.java|https://github.com/WAKU-TAKE-A/IJToolsUsingOpenCV/blob/master/OCV__LoadLibrary.java]] （以前の動画のサンプル）
* [[OCV_BoundingRect.java|https://github.com/WAKU-TAKE-A/IJToolsUsingOpenCV/blob/master/OCV_BoundingRect.java]] （以前の動画のサンプル）

## サンプル画像
* [[BoundingRect_Sample.bmp|http://www.ne.jp/asahi/umi/noboru/img/BoundingRect_Sample.bmp]] （以前の動画のサンプル）
