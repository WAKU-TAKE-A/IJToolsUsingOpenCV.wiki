# ExtendedPluginFilterの動作を確認しよう！
ExtendedPluginFilterは、ImageJにおいて非常に重要なインターフェースです。  
他にもインターフェースはありますが、とりあえずこれを覚えておけば、他のものは推測できると思います。

プログラミング～動作確認までを行った動画を作成しましたので、ご覧ください。（下のGIF画像はダイジェスト版です）

[![MyVideo](https://github.com/WAKU-TAKE-A/IJToolsUsingOpenCV/wiki/img/Let_us_check_the_operation_of_ExtendedPlugInFilter.gif)](https://youtu.be/JB6wTTqLFT8)  
(https://youtu.be/JB6wTTqLFT8)

## サンプルプログラム
* [EX_ExtPlgFlt.java](https://github.com/WAKU-TAKE-A/IJSampleProgram/blob/master/EX_ExtPlgFlt.java)

## サンプル画像
* [ExtendedPlugInFilter_Sample0.bmp](https://github.com/WAKU-TAKE-A/IJToolsUsingOpenCV/wiki/img/ExtendedPlugInFilter_Sample0.bmp)
* [ExtendedPlugInFilter_Sample1.bmp](https://github.com/WAKU-TAKE-A/IJToolsUsingOpenCV/wiki/img/ExtendedPlugInFilter_Sample1.bmp)
* [ExtendedPlugInFilter_Sample2.bmp](https://github.com/WAKU-TAKE-A/IJToolsUsingOpenCV/wiki/img/ExtendedPlugInFilter_Sample2.bmp)

あと動画の途中で出てくる、build.xmlの編集内容は以下の通りです。

```xml
    <move todir="plugins">
        <fileset dir="${build.classes.dir}" includes="EX_*.class"/>
    </move>
```
