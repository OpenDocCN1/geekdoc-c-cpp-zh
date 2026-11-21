![](bbox=[0.22, 0.11, 0.73, 0.38])

# 13.13 Application of Mobile Cloud Computing in Defense Sector

The defense department wants to use handheld mobile devices in the battlefield. By using these devices, a lot of tasks, such as image recognition, natural language processing, decision making, and mission planning, can be performed. For example, to easily identify a key target with high accuracy, a soldier can wear night vision goggles having the capabilities of object recognition. In object recognition applications, the accuracy of identifying the target and the time latency are important factors. The accuracy is controlled by an object recognition algorithm. This algorithm requires high computation power [14], but the mobile devices are not capable of doing large computation, so identifying the target object with high accuracy is a big challenge as time is critical in warfare. Various challenges in this field are as follows:

+   1. When we want to access the sheer volume of information (i.e., big data), the computation time is increased significantly.
+   2. Mobile devices in battlefield are connected to remote servers via satellite links. The latency of those links is far from negligible.
+   3. As mobile devices have limited storage capacity, they can utilize only locally available resources.

All these challenges can be dealt with the help of MCC, as shown in Figure 13.11.

In this architecture, a mobile device can take a picture of an observed object and send a request to the cloud server by attaching the image with the request. Then, the server can compare this image with images stored in its database. After that, it returns a matched result to the mobile device. The results are transferred via satellite. To reduce the delay, cloudlets can be used between mobile devices and cloud for data preprocessing and caching. The mobile device would send the picture to the cloudlet with the help of a high-speed link and the cloudlet carries out some or all the required processing. If the cloudlet is not