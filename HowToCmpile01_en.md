# How to use OpenCV from ImageJ
I created plugin using "[boundingRect()](http://docs.opencv.org/master/d3/dc0/group__imgproc__shape.html#gacb413ddce8e48ff3ca61ed7cf626a366)" function  of OpenCV.

The following video describes how to compile source codes.

[![MyVideo](https://github.com/WAKU-TAKE-A/IJToolsUsingOpenCV/wiki/img/How_to_use_OpenCV_from_ImageJ.gif)](https://youtu.be/MSeVE_0RYM8)  
(https://youtu.be/MSeVE_0RYM8)

##Sample programs
* [OCV__LoadLibrary.java](https://github.com/WAKU-TAKE-A/IJToolsUsingOpenCV/blob/master/OCV__LoadLibrary.java)
* [OCV_BoundingRect.java](https://github.com/WAKU-TAKE-A/IJToolsUsingOpenCV/blob/master/OCV_BoundingRect.java)

##The sample image
* [BoundingRect_Sample.bmp](https://github.com/WAKU-TAKE-A/IJToolsUsingOpenCV/wiki/img/BoundingRect_Sample.bmp)

##Remarks
* It is better not "plugins" keyword to the name of the project.
* **When the plugin are used in Fiji, turn on the checkbox of "Build JAR after Compiling". And In "-post-compile", change "move" into "copy"**
* Add the following in "-post-compile".
```xml
        <move todir="plugins">
            <fileset dir="${build.classes.dir}" includes="OCV_*.class"/>
        </move>
```
