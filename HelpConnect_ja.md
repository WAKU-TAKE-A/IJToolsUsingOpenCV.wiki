# OCV_ConnectedComponentsWithStats

## 注意点
![MyPicture](https://github.com/WAKU-TAKE-A/IJToolsUsingOpenCV/wiki/img/connected_01.jpg)

「Labeled image」や「Results」は「connectedComponentsWithStats()」が出力した結果です。

「ROI Manager」のROIは、それぞれのラベルの外周をWandツールで抽出したものです。<br>
図のように中身が中空の図形については注意が必要です。

あと、0.9.7.5より、connectedComponentsWithStats()の第6引数（int ltype）を、CV_16UからCV_32Sに変更し、ImageJにおける「Labeled image」も16bitから32bitに変更しました。

ラベリングできる数が増えました。
