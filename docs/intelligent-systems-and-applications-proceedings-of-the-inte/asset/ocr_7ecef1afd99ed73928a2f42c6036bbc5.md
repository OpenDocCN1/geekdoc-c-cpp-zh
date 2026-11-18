![](bbox=[0.39, 0.08, 0.61, 0.23])

Fig. 4: Thresholds and conditions for video segmentation

We then can determine whether the current frame is the first frame of one new video segment or not. The control flow chart is shown in Fig.5. The reason why adopting color feature only for scene change detection is that it is effective and can yield accurate scene change detection performance in our test videos.

![](bbox=[0.28, 0.37, 0.72, 0.74])

Fig. 5: The flowchart to perform video segmentation

# 3.2 Multi Feature Extraction

After performing the video segmentation procedure by the scene detection algorithm, a large number of video shots can be obtained from the video database. We then can extract video feature descriptors from these segmented video shots. For robust