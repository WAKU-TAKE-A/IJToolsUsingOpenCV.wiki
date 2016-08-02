# WK_HoughCircles

## Description of parameters
[Hough transform](https://en.wikipedia.org/wiki/Hough_transform) is a feature extraction technique used in image analysis. I made this plugin without using OpenCV.  
* min_radius
  * The minimum radius of the circle to detect
* max_radius
  * The maximum radius of the circle to detect
* mode
  * The number of the steps
* min_votes
  * The minimum number of votes
  * To reduce this parameter, the detection number of circles is increased.
* range_to_judge_same
  * the range to judge the same circle
* enable_add_roi
  * enable to add ROIs to RoiManager
* enable_display_table
  * enable to display the ResultsTable
* enable_output_hough_image
  * enable to display the hough image
  * The Hough image is a stack image.
  