the object to the shooting camera. But in reality the irregular movement of camera and shooting scene may cause the poor result and discontinuity in depth estimation.

This paper combines the spatial and temporal information of the video to estimate the depth. To reduce the depth estimation error caused by the movement of the camera, the global motion vector is taken into account for correction, which will greatly enhance the consistency of the estimated video depth result.

# 2 Proposed algorithm

Figure 1 shows the framework of our video depth estimation algorithm. Our method can be divided into three stages: initial depth estimation (Stages 1-1 and 1-2), depth propagation from reference frame (Stage 2-1) and depth optimization (Stage 3).

![](bbox=[0.3, 0.33, 0.85, 0.54])

Fig. 1. Block diagram for video depth inference