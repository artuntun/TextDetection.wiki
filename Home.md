This is the implementation of the paper: "Detecting Text in Natural Scenes with Stroke Width Transform"

Here is the process that the algorithm go through:

**1. Original Photo:**

![](https://github.com/artuntun/TextDetection/blob/master/pictures/Selection_017.png?raw=true)


**2. Canny edge detector (OpenCV)**

![](https://github.com/artuntun/TextDetection/blob/master/pictures/canny.png?raw=true)

**3. Stroke Width Transform: **

![](https://github.com/artuntun/TextDetection/blob/master/pictures/swt.png?raw=true)

![](https://github.com/artuntun/TextDetection/blob/master/pictures/swt2.png?raw=true)

**4. Segmentation of elements with similar stroke**

![](https://github.com/artuntun/TextDetection/blob/master/pictures/segmentation.png?raw=true)

the segmentation is done by the algorithm blob labeling..

![](https://github.com/artuntun/TextDetection/blob/master/pictures/segmentation2.png?raw=true)

**5. Filtering elements, by variance of stroke, size...**

![](https://github.com/artuntun/TextDetection/blob/master/pictures/filtering.png?raw=true)

**6. Concatenate candidate letters to make words**

![](https://github.com/artuntun/TextDetection/blob/master/pictures/filter2.png?raw=true)