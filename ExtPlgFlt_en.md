# Let's check the operation of ExtendedPlugInFilter !
ExtendedPluginFilter is a very important interface int ImageJ.  
There are other are interfaces, but how to use other interfaces are understood from how to use this.

I created the movie of checking the operation.

[![MyVideo](https://github.com/WAKU-TAKE-A/IJToolsUsingOpenCV/wiki/img/Let_us_check_the_operation_of_ExtendedPlugInFilter.gif)](https://youtu.be/JB6wTTqLFT8)  
(https://youtu.be/JB6wTTqLFT8)

## The sample program
* [[EX_ExtPlgFlt.java|https://github.com/WAKU-TAKE-A/IJSampleProgram/blob/master/EX_ExtPlgFlt.java]]

## The sample images
* [[ExtendedPlugInFilter_Sample0.bmp|https://github.com/WAKU-TAKE-A/IJToolsUsingOpenCV/wiki/img/ExtendedPlugInFilter_Sample0.bmp]]
* [[ExtendedPlugInFilter_Sample1.bmp|https://github.com/WAKU-TAKE-A/IJToolsUsingOpenCV/wiki/img/ExtendedPlugInFilter_Sample1.bmp]]
* [[ExtendedPlugInFilter_Sample2.bmp|https://github.com/WAKU-TAKE-A/IJToolsUsingOpenCV/wiki/img/ExtendedPlugInFilter_Sample2.bmp]]

The edited part of build.xml is as follows.

```xml
    <move todir="plugins">
        <fileset dir="${build.classes.dir}" includes="EX_*.class"/>
    </move>
```
