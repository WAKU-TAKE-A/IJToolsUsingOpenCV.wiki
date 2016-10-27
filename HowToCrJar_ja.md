# jarファイルの作り方（例えばFiji用）
classファイルをjarファイル化すると、有効な場合があります。

1. 配布時に一つにまとまっていると便利
2. Fijiで問題が発生しにくい
  - Fijiにて、classファイルで「IJToolsUsingOpenCV」のプラグインを使うとします。「OCV__LoadLibrary」を実行後に、「OCV_***」を実行しても「Imgproc」を見つけることができません。（ImageJでは問題無いのですが。原因は分かりません。）

jarファイルを作る方法を以下の動画にて説明します。（NetBeans8.1です）

[![](http://img.youtube.com/vi/ORe7Gk072jM/0.jpg)](https://www.youtube.com/watch?v=ORe7Gk072jM)

「コンパイル後にJARをビルド」を使わず、build.xmlのタスクで実現します。  
こうすることで、より自由なJARの作成が可能になります。

途中で追加しているタスクは、以下の通りです。

```xml

        <jar jarfile="IJTools_UsingOpenCV.jar">
            <fileset dir="plugins" includes="OCV_*.class"/>
            <manifest>
                <attribute name="Main-Class" value="Main" />
            </manifest>
        </jar>
        <jar jarfile="IJTools_Waku.jar">
            <fileset dir="plugins" includes="WK_*.class"/>
            <manifest>
                <attribute name="Main-Class" value="Main" />
            </manifest>
        </jar>
```