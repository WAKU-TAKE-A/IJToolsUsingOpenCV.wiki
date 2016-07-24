[English description ->](#eng)  
[日本語の説明（外部リンク） ->](file:///C:/Users/nishida/Desktop/GIT/takehito_hp/index_base.html#Let's_check_the_operation_of_ExtendedPlugInFilter_eng)

# <a name="eng">Let's check the operation of ExtendedPlugInFilter
"ExtendedPluginFilter" is an interface in the Java programming language. It is very important. 

Please see programming and testing video.

[![MyVideo](https://github.com/WAKU-TAKE-A/IJToolsUsingOpenCV/wiki/img/Let_us_check_the_operation_of_ExtendedPlugInFilter.jpg)](https://youtu.be/JB6wTTqLFT8)

## The sample program
* [EX_ExtPlgFlt.java](https://github.com/WAKU-TAKE-A/IJSampleProgram/blob/master/EX_ExtPlgFlt.java) 

## Sample images
* [ExtendedPlugInFilter_Sample0.bmp](https://github.com/WAKU-TAKE-A/IJToolsUsingOpenCV/wiki/img/ExtendedPlugInFilter_Sample0.bmp)
* [ExtendedPlugInFilter_Sample0.bmp](https://github.com/WAKU-TAKE-A/IJToolsUsingOpenCV/wiki/img/ExtendedPlugInFilter_Sample1.bmp)
* [ExtendedPlugInFilter_Sample0.bmp](https://github.com/WAKU-TAKE-A/IJToolsUsingOpenCV/wiki/img/ExtendedPlugInFilter_Sample2.bmp)

The editing points of build.xml are as follows.

```
    <move todir="plugins">
        <fileset dir="${build.classes.dir}" includes="EX_*.class"/>
    </move>
```