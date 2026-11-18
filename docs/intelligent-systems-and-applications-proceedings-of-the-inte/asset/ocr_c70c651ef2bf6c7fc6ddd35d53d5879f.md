# Content-aware Stereoscopic Image Retargeting Using Non-homogeneous Warping

Yu-Hao Chang and Jin-Jang Leou
Department of Computer Science and Information Engineering
National Chung Cheng University
ChiaYi 621, Taiwan, ROC
{cyhao10lm, jjleou}@cs.ccu.edu.tw

Abstract. In this study, a content-aware stereoscopic image retargeting approach using non-homogeneous warping is proposed. The proposed approach contains three major stages: preprocessing, optimization, and transformation. In the preprocessing stage, the initial scaling factor map, the disparity map (by stereo matching), and the importance map of each input stereoscopic image pair are computed. In the optimization stage, to find the optimal scaling factor maps S*, stereoscopic image retargeting is to minimize an energy function combining image and stereo quality energies. Based on the optimal scaling factor maps, in the transformation stage, the retargeted stereoscopic image pair is obtained by pixel fusion. Based on the experimental results obtained in this study, the performance of the proposed approach is better than those of three comparison approaches.

Keywords: Stereoscopic image retargeting, non-homogeneous warping, scaling factor map, disparity map, importance map.

# 1 Introduction

Recently, stereoscopic contents (images and videos) become popular due to the rapid development of stereoscopic displays,which may have different aspect ratios and resolutions. Homogeneous scaling and cropping may be employed. However, they may cause visual distortions and content losses. Content-aware image retargeting may adapt image contents to different aspect ratios and resolutions, maintaining important areas by propagating distortions to unimportant and homogeneous areas. However, direct extension of content-aware image retargeting to stereoscopic image retargeting is not a wise choice. That is because the nature of stereoscopic images, such as object shape inconsistency and disparity changing in important areas, may not be well treated. Content-aware stereoscopic image retargeting will adapt stereoscopic contents to displays of different aspect ratios and resolutions.