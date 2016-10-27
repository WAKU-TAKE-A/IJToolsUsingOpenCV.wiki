# How to create a jar file for Fiji etc
It's effective to pack the class filese which are ImageJ plugins.

1. It is useful when you distribute.
2. A problem rarely occurs in Fiji.

How to make the jar files is explained in the following movie.（NetBeans8.1）

[![](http://img.youtube.com/vi/ORe7Gk072jM/0.jpg)](https://www.youtube.com/watch?v=ORe7Gk072jM)

"Build JAR after Compiling" isn't used. The task of "build.xml" is used.

The added task is as follows.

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