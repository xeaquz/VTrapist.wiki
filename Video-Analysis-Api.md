# 1) Import module

import numpy as np

import cv2

from pytube import YouTube

from PIL import Image


***

# 2) Read Video
input the root of your video.

print('input your video root : ')
## root_video=input()

![image](https://user-images.githubusercontent.com/44600628/85867417-d5d2dc00-b803-11ea-901f-7e98c8cebb18.png)

![image](https://user-images.githubusercontent.com/44600628/85867582-13376980-b804-11ea-9407-853861babf49.png)


***

# 3) Detect Corner

## p0=Detect_Corner(old_gray,**feature_params)

old_gray : previous image frame gets gray scale.
feature_params : to detect the feature set the parameter. In this code
set the

![image](https://user-images.githubusercontent.com/44600628/85868579-6eb62700-b805-11ea-921a-3dbd8f4fae92.png)

basic value.

and this function works like

![image](https://user-images.githubusercontent.com/44600628/85868630-88576e80-b805-11ea-9e63-6bcfd3a3a729.png)


It does Shi-Tomashi corner detection algorithm.


***

#  4) Optical Flow
## p1, st, err=Cal_OpticalFlow(old_gray,frame_gray,p0,**lk_params)

old_gray : previous image frame gets gray scale.

frame_gray : present image frame gets gray scale.

p0 = result of Shi-Tomashi cornerdetection algorithm.

**lk_params : parameter of optical flow.

![image](https://user-images.githubusercontent.com/44600628/85869784-2566d700-b807-11ea-97d5-a9b7f95eec9c.png) 

Code

![image](https://user-images.githubusercontent.com/44600628/85870021-7d054280-b807-11ea-992d-a368057e08e3.png)


***

# 5)  Result

![1111](https://user-images.githubusercontent.com/44600628/85870583-2a785600-b808-11ea-889f-9551dfd028f5.png)