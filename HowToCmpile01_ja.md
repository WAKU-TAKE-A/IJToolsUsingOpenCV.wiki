# ImageJからOpenCVを利用する方法について
OpenCVの関数[boundingRect()](http://docs.opencv.org/3.1.0/d3/dc0/group__imgproc__shape.html#gacb413ddce8e48ff3ca61ed7cf626a366)を利用するプラグインを作りました。

以下の動画で説明します。（下のGIF画像はダイジェスト版です）

[![MyVideo](https://github.com/WAKU-TAKE-A/IJToolsUsingOpenCV/wiki/img/How_to_use_OpenCV_from_ImageJ.gif)](https://youtu.be/MSeVE_0RYM8)  
(https://youtu.be/MSeVE_0RYM8)

サンプルプログラムとサンプル画像は以下にあります。

## サンプルプログラム
* [[OCV__LoadLibrary.java|https://github.com/WAKU-TAKE-A/IJToolsUsingOpenCV/blob/master/OCV__LoadLibrary.java]]
* [[OCV_BoundingRect.java|https://github.com/WAKU-TAKE-A/IJToolsUsingOpenCV/blob/master/OCV_BoundingRect.java]]

## サンプル画像
* [[BoundingRect_Sample.bmp|https://github.com/WAKU-TAKE-A/IJToolsUsingOpenCV/wiki/img/BoundingRect_Sample.bmp]]

## 簡単な説明
* 25秒、ダウンロード
  - バージョン3.0以上でラベリング関数が利用できるようになります。
* 1分、プロジェクトの名前
  - プロジェクトの名前に「plugins」のキーワードは入れない方が良いです。プラグインがImageJに登録される階層がおかしくなる場合があります。
* 2分20秒、プロバティ設定
  - 「コンパイル後にJARをビルド」のチェックをOFFします。Fijiで利用する場合にはJAR化しておく必要があります。~~この場合、チェックをONします。更に「-post-compile」において、moveをcopyに変更してください。~~[jarファイルの作り方（例えばFiji用）](HowToCrJar_ja)を参照してください。
* 3分30秒4、xml編集
  - 「-post-compile」に以下を追加します
```xml
        <move todir="plugins">
            <fileset dir="${build.classes.dir}" includes="OCV_*.class"/>
        </move>
```
* 4分35秒、コーディング
  - 今回は設定部分に注目しています。コーディングについては説明しません。しかし今後、サンプルプログラムをアップして簡単な説明を書くような形式で、発信できたら良いなと思っています。

