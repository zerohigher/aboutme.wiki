## Overview
This is an application that tracks hands with Microsoft Kinect.  
I used Kinect, which measures Z values regardless of lighting changes.
　  
　  　
## Tech
Microsoft Kinect, OpenNI, OpenCV, C, Distance Transform Matrix
　  
　  
## System Architecture
![image](https://github.com/zerohigher/aboutme/assets/7823633/c1cd4787-c85d-4ee2-9948-476cb14a39ac)  
　  
　  
## Descriptions
1. It perform binarization.
2. Applied a matrix to a binarized image.
3. You can find the center of a hand.
4. Increase the radius until get the background.
5. Go around circle and check for fingers.  
![image](https://github.com/zerohigher/aboutme/assets/7823633/49fa2f0f-a1ed-4ed0-9f06-702be953205c)  
　  
　  
## Result
![image](https://github.com/zerohigher/aboutme/assets/7823633/12034cf0-dffc-4e1a-92f6-4c808bb3297b)
![image](https://github.com/zerohigher/aboutme/assets/7823633/1bc9d4b0-848b-41ce-b665-5c0591203146)  
Demo : [https://youtu.be/dfAo_cnFIL4?si=5dRSLnMHq3HeiSvT](https://youtu.be/dfAo_cnFIL4?si=5dRSLnMHq3HeiSvT)