## Overview
This framework is a display engine that handles DRM(Direct Rendering Manager).  
It can get information of sink device (TV, monitor ...) and control it.  
　　
　　

## Structure
It is designed to support multiple applications, each of which communicates with the server by creating an instance through the TDM Client.  
The Server runs in the background, manages one or more Client Instances, and provides APIs to the Applications.  
It is compliant with LVDS, HDMI, and DisplayPort specifications and supports the features required for certification.  

　　
　　