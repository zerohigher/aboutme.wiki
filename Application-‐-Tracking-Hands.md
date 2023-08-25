### Overview
This is an application that tracks hands with Microsoft Kinect.  
I used Kinect, which measures Z values regardless of lighting changes.
　  
　  
### Descriptions
1. It perform binarization.
2. Applied a matrix to a binarized image.
3. You can find the center of a hand.
4. Increase the radius until get the background.
5. Go around circle and check for fingers.
　  
　  
### Result
![image](https://github.com/zerohigher/aboutme/assets/7823633/12034cf0-dffc-4e1a-92f6-4c808bb3297b)
![image](https://github.com/zerohigher/aboutme/assets/7823633/1bc9d4b0-848b-41ce-b665-5c0591203146)  
Demo : [https://youtu.be/dfAo_cnFIL4?si=5dRSLnMHq3HeiSvT](https://youtu.be/dfAo_cnFIL4?si=5dRSLnMHq3HeiSvT)
　  
　  
### Tech
Microsoft Kinect, OpenNI, OpenCV, C, Distance Transform Matrix