# 8.9 Applications of Mobile Social Cloud

Numerous applications have been developed with the integrated mobile social cloud environment.

# 8.9.1 Cloud-Assisted Adaptive Video Streaming

Disruptions and buffering delays are the major problems in video streaming, nowadays. To address these issues, a framework of cloud-assisted services has emerged [13]. Traditional adaptive streaming frameworks, such as Microsoft’s smooth streaming technique as well as Adobe’s and Apple’s HTTP adaptive live streaming, had to maintain multiple replicas of the video with various bit rates, thus putting a huge storage burden on the server. Therefore, the recent H.264 Scalable Video Coding (SVC) technique has gained much attention. SVC defines a diverse profile of video streaming with one base layer (BL) and multiple enhancement layers (ELs). If only the BL is delivered, a video can be decoded and displayed at the lowest quality. When more ELs are delivered, a better quality of the video stream can be achieved. These sub-streams can be encoded by exploiting three scalabilities:

+   1. Spatial scalability by layering image resolution, that is, screen pixels
+   2. Temporal scalability by layering the frame rate
+   3. Quality scalability by layering the image compression, which can offer videos for a high variety of qualities with relatively less storage overhead

Cloud-assisted adaptive video streaming is shown in Figure 8.18.

The whole video storing and streaming system in the cloud is called Video Cloud (VC). There is a large-scale Video Base (VB) in VC. The VB stores most of the popular video clips from video service providers (VSPs). A temporary Video Base (tempVB) stores new candidates for popular videos to serve as a cache. The VC also keeps running a collector to seek popular videos from VSPs, re-encode the collected videos into SVC format,

![](bbox=[0.15, 0.635, 0.85, 0.88])

FIGURE 8.18 Cloud-assisted adaptive video streaming.