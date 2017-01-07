# OCV_WarpAffine

## A brief Description
Using 2×3 matrix, applies an affine transformation to an image.  

dst(x,y) = src(M<sub>11</sub>x + M<sub>12</sub>y + M<sub>13</sub>, M<sub>21</sub>x + M<sub>22</sub>y + M<sub>23</sub>)

It's as follows as related plugins.

* OCV_GetAffineTransform
 - Calculates an affine transform from three pairs of the corresponding points.
* OCV_GetRotationMatrix2D
 - Calculates an affine matrix of 2D rotation.
* OCV_InvertAffineTransform
 - Inverts an affine transformation.

## Sample
A simple shape matching was made. Try it in the following procedures.  
* Download the zip file from [here](https://github.com/WAKU-TAKE-A/IJSampleProgram/blob/master/Sample_WK_Humoments.zip).
* Unzip the file.
* Open all files with ImageJ.
* Run OCV__LoadLibrary.
* Run MatchShapes_UsingHuMoments_Macro.txt (Macros -> Run Macro)