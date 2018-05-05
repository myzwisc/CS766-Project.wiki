Model: Faster RCNN (detect and recognize face)
Training: NVIDIA GTX1060, 14 hours
Result: 7 FPS, 71% mAP (3 classes)

![](https://github.com/myzwisc/CS766-Project/blob/master/ExpRCNN.png)

Analysis: too slow in real-time detection;
                 faces are more similar than general objects
                 dataset is too small → boxes are too large;
