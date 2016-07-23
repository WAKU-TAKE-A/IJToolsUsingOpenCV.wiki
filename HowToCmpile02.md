[English description ->](#eng)  
[日本語の説明（外部リンク） ->](http://www.ne.jp/asahi/umi/noboru/#How_to_use_OpenCV_from_ImageJ_Part2)

# <a name="eng">How to use OpenCV from ImageJ Part2
I created sample programs of the following functions. I think that the following functions are not available in the standard ImageJ.

* convexHull()
  - Finds the convex hull of a point set.
* fitEllipse()
  - Fits an ellipse around a set of 2D points.
* minAreaRect()
  - Finds a rotated rectangle of the minimum area enclosing the input 2D point set.
* minEnclosingCircle()
  - Finds a circle of the minimum area enclosing a 2D point set.

For more information, please see the video.

[![MyVideo](https://github.com/WAKU-TAKE-A/IJToolsUsingOpenCV/wiki/img/How_to_use_OpenCV_from_ImageJ_part2.jpg)](http://www.youtube.com/embed/eEgV6jvVV0c)

<iframe width="560" height="315" src="" frameborder="0" allowfullscreen></iframe>

Sample programs and the sample image are located in the following.

##Sample programs
* [OCV_ConvexHull.java](https://github.com/WAKU-TAKE-A/IJToolsUsingOpenCV/blob/master/OCV_ConvexHull.java)
* [OCV_FitEllipse.java](https://github.com/WAKU-TAKE-A/IJToolsUsingOpenCV/blob/master/OCV_FitEllipse.java) 
* [OCV_MinAreaRect.java](https://github.com/WAKU-TAKE-A/IJToolsUsingOpenCV/blob/master/OCV_MinAreaRect.java) 
* [OCV_MinEnclosingCircle.java](https://github.com/WAKU-TAKE-A/IJToolsUsingOpenCV/blob/master/OCV_MinEnclosingCircle.java) 
* [OCV__LoadLibrary.java](https://github.com/WAKU-TAKE-A/IJToolsUsingOpenCV/blob/master/OCV__LoadLibrary.java) （previous video）
* [OCV_BoundingRect.java](https://github.com/WAKU-TAKE-A/IJToolsUsingOpenCV/blob/master/OCV_BoundingRect.java) （previous video）

##The sample Image
* [BoundingRect_Sample.bmp](https://github.com/WAKU-TAKE-A/IJToolsUsingOpenCV/wiki/img/BoundingRect_Sample.bmp) （previous video）