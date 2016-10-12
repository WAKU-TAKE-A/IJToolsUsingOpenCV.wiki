I take notes of how to make a mask for grabCut().

All areas of a mask image have to be formed with brightness to 0-3.  
0 : A background.  
1 : A foreground.  
2 : It seems to be a background.  
3 : It seems to be a foreground.  

If I don't think out a method to make a mask image , brightness is too low, and I don't know at all what was drawn where.

A example of how to make a mask image is the following.

* Prepare for the 8bit grayscale image , its size is same as the target image and its all pixel is 0.
* Set 2 to the forground color.
* Run Edit -> Fill
* Run Image -> Overlay -> Add Image, overlay the target image. The opacity is about 50.
* Set 3 to the foreground color.
* Run Image -> Adjust -> Threshold , the upper threshold and the lower threshold is 3.
* Draw lines.

Because red lines is drawn, the work becomes easy.