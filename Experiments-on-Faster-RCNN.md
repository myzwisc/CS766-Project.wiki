Our dataset for Faster RCNN contains 360 images of humans, which has three different classes - "zyw", "myz", "lmt". We use 300 of them for training and the rest 60 for testing. The dataset is taken from different perspectives, different posts, different overlapping by other desired (person) and non-desired (paper) objects.

![](https://github.com/myzwisc/CS766-Project/blob/master/data.png)

Model: Faster RCNN (detect and recognize face)
Training: NVIDIA GTX1060, 14 hours
Result: 7 FPS, 71% mAP (3 classes)

![](https://github.com/myzwisc/CS766-Project/blob/master/ExpRCNN.png)

Analysis: too slow in real-time detection; faces are more similar than general objects; dataset is too small; boxes are too large;
