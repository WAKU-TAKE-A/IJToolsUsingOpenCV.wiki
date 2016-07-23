# WK_HoughCircles
[English description of parameters->](#eng)  
[パラメータの日本語の説明 ->](#ja)

# <a name="eng">Description of parameters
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
  * the range to judge the same circle when the vote is the same
* enable_add_roi
  * enable to add ROIs to RoiManager
* enable_display_table
  * enable to display the ResultsTable
* enable_output_hough_image
  * enable to display the hough image
  * The Hough image is a stack image.

# <a name="ja">パラメータの説明
[ハフ変換](https://ja.wikipedia.org/wiki/ハフ変換)は、画像処理における特徴抽出法の一つで、直線や円を抽出を行うものです。本プラグインは、勉強のためOpenCVは使わずに自分で実装しました。  
* min_radius
  * 検出する円の最小半径
* max_radius
  * 検出する円の最大半径
* mode
  * 検出時のステップ数
* min_votes
  * 最小投票数
  * これを小さくしすぎると、検出する円が増えすぎてしまいます
* range_to_judge_same
  * 投票数が同じ時、同一の円を抽出しているとみなす範囲
* enable_add_roi
  * RoiManagerに検出した円のROIを追加します
* enable_display_table
  * ResultsTableを表示します
* enable_output_hough_image
  * Hough画像を表示します
  * スタック画像です