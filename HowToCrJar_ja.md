工事中


# jarファイルの作り方（例えばFiji用）
ImageJプラグインであるclassファイルを、jarファイル化すると、有効な場合があります。

1. 配布時に一つにまとまっていると便利
2. Fijiで問題が発生しにくい
  - Fijiにて、jar化しないで「IJToolsUsingOpenCV」を使うとします。「OCV__LoadLibrary」を実行後に、「OCV_***」を実行しても「Imgproc」を見つけることができません。

jarファイルを作る方法を以下の動画にて説明します。（NetBeans8.1です）

[![](http://img.youtube.com/vi/ORe7Gk072jM/0.jpg)](https://www.youtube.com/watch?v=ORe7Gk072jM)

途中で追加しているタスクは、[こちら](https://github.com/WAKU-TAKE-A/IJSampleProgram/blob/master/added_task_01.txt)にあります。