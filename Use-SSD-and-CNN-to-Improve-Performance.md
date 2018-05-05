We combine SSD and CNN to achieve improvement compared to Faster RCNN. Basically we use a CNN layer as follows:

![](https://github.com/myzwisc/CS766-Project/blob/master/CNN.png)

The dataset is till human images, but is a little different. Now our training set contains 428 images, and we use 55 images for validation. The last 55 images are used for testing. The total number of classes is 42 instead of 3, so the task is in general much more difficult than the previous one. Some images examples are shown below.

![](https://github.com/myzwisc/CS766-Project/blob/master/data2.png)

The experimental results is as follows. On validation set and test set, we achieve 82% classification accuracy. The processing speed of our system is 110 faces/0.2s, which is much faster than simply using Faster RCNN.

![](https://github.com/myzwisc/CS766-Project/blob/master/expSSD_CNN.png)