
## 4 Conclusions

In this paper, we proposed a two-level near-duplicate video detection method based on invariant moments and feature point matching. To reduce the computational complexity of near-duplicate video detection, a coarse-to-fine approach was adopted in the proposed method. The proposed method is composed of several parts: key frame selection, invariant moment calculation, feature extract and matching, spatial and temporal similarity measurement, and near-duplicate classifier. For each shot, the proposed method can extract at least one key-frame. After key-frame selection, the proposed method coarsely finds the corresponding frame pairs based on invariant moments. For each chosen frame pair, SURF is used to find the corresponding point pairs between the query frame and the test one. After feature-level, spatial-level, and temporal-level similarity measurement, we can decide whether the query video clip and the test one are near-duplicate.

Experimental results show that the accuracy rate of the proposed method is 98.6%. The result shows that our method can function well for some operations, rescaling, noise adding, and frame-rate change.

## References

- 1. J. Zhu, C. H. Steven, R. Michael, and S. Yan, "Near-duplicate key frame retrieval by non-rigid image matching," in Proc. ACM Int. Conf. Multimedia, pp. 41–50, 2008.
- 2. X. Wu, A. G. Hauptmann, and C.-W. Ngo, "Practical elimination of near duplicates from web video search," in Proc. ACM Int. Conf. Multimedia, pp. 218–227, 2007.
- 3. P.-H. Wu, T. Thajchayapong, and C. J. Kuo, "Detecting duplicate video based on camera translational behavior," in Proc. IEEE Int. Conf. Image Process., pp. 237–240, Nov. 2009.
- 4. H.-S. Min, J. Y. Choi, W. De Neve, and Y. M. Ro, "Bimodal fusion of low-level visual features and high-level semantic features for near-duplicate video clip detection," Signal Processing: Image Communication, vol. 26, no. 10, pp. 612–627, 2011.
- 5. C. Gong, Y. Huang, X. Cheng, and S. Zhai, "Detecting near-duplicates in large-scale short text databases," in Proc. the 17th Pacific-asia conference on Advances in knowledge discovery and data mining, pp. 877–883, 2008.
- 6. G. S. Manku, A. Jain, and A. D. Sarma, "Detecting near-duplicate for web crawling," in Proc. the 16th international conference on World Wide Web, pp. 141–150, 2007.
- 7. A. Joly, O. Buisson, and C. Frelicot, "Content-based copy retrieval using distortion-based probabilistic similarity search," IEEE Trans. Multimedia, vol. 9, no. 2, pp. 293–306, Feb. 2007.
- 8. C. Kim and B. Vasudev, "Spatiotemporal sequence matching for efficient video copy detection," IEEE Trans. Circuits Syst. Video Tech., vol. 15, no. 1, pp. 127–131, Jan. 2005.
- 9. T. C. Hoad and J. Zobel, "Detection of video sequences using compact signatures," ACM Trans. Inform. Syst., vol. 24, no. 1, pp. 1–50, 2006.
- 10. O. Küçük, Tunç, M. Baştan, U. Güdürkbay, and O. Ulusoy, "Video copy detection using multiple visual cues and MPEG-7 descriptors," J. Vis. Visual Communication and Image Representation, vol. 21, no. 8, pp. 838–849, 2010.
- 11. H.-S. Min, J. Y. Choi, W. De Neve, and Y. M. Ro, “Bimodal fusion of low-level visual features and high-level semantic features for near duplicate video clip detection,” Signal Process.: Image Communication, vol. 26, no. 10, pp. 612–627, 2011.
- 12. A. A. Fatima, R. Karthik, and V. Vaidehi, “Image stitching with combined moment invariants and SIFT features,” Procedia Computer Science, vol. 19, pp. 420–427, 2013.
- 13. D. G. Lowe, “Distinctive image features from scale-invariant key-points,” International Journal of Computer Vision, vol. 60, no. 2, pp. 91–110, 2004.
- 14. H. Bay, A. Ess, T. Tuytelaars, and L. V. Gool, “Speeded-Up Robust Features (SURF),” Computer Vision and Image Understanding, vol. 110, no. 3, pp. 346–359, 2008.
- 15. Format Factory Official website: http://www.ppegasi.com/
- 16. Guo-Shiang Lin and Jie-Fan Chang, “Detection of frame duplication forgery in videos based on spatial and temporal analysis,” International Journal of Pattern Recognition and Artificial Intelligence, vol. 26, no. 7, pp. 1250017-1–1250017-18, 2012.
- 17. Tang-You Chang, Shen-Chuan Tai, and Guo-Shiang Lin, “A passive multi-purpose scheme on periodicity analysis of CFA artifacts for image forensics,” Journal of Visual Communication and Image Representation, vol. 25, no. 6, pp. 1289–1298, 2014.
- 18. W. C. Hu and W. H. Chen, “Effective forgery detection using DCT+SVD-based watermarking for region of interest in key frames of vision-based surveillance,” International Journal of Computational Science and Engineering, vol. 8, no. 4, pp. 297–305, 2013.

## Combining SURF Features with GMM Classifier in Multi-Pose Face Recognition

Shinfeng D. Lin, Ding-En Wang, Chih-Yao Chuang

Department of Computer Science and Information Engineering
National Dong Hwa University, Hualien, Taiwan, R.O.C.
E-mail: david@mail.ndhu.edu.tw

**Abstract.** This paper aims to investigate a multi-pose face recognition system based on an effective design of classifier using SURF feature. In training phase, the proposed method utilizes SURF features to calculate similarity between two images from different poses of the same face. Face recognition model (GMM) is trained using the robust SURF features from different poses. In testing phase, feature vectors corresponding to the test images are input to all trained models for the decision of the recognized face. Experimental results are presented to demonstrate the comparative performance of the proposed method.

**Keywords:** Face recognition, SURF, Gaussian Mixture Model.

## 1 Introduction

Biometric Face recognition is important and useful for many applications, such as homeland security, video surveillance, law enforcement, and identity management. Although many face recognition approaches reported satisfactory performance, their successes are limited to the conditions of controlled environment, which are unrealistic in the real world. There are several variations that add to the difficulty of face recognition including pose, illumination, facial expression, and occlusion. The variation of pose can greatly affect the performance of a face recognition because it makes the appearances of a person quite different. Therefore, the multi-pose face recognition remains a challenging research topic.

Many face recognition methods were proposed, including principal component analysis [1], Fisher discriminant analysis [2], template matching [3], modular PCA [4], line edge maps (LEMs) [5], and elastic bunch graph matching (EBGM) [6]. These methods may not be suitable to be directly applied to the multi-pose face recognition. On the other hand, a number of approaches have been proposed to deal with pose problem [7]. Recently, face recognition with assistance of 3D models becomes one of the successful approaches, especially when dealing with pose variations [8-9]. However, the 3D to 2D registration is not trivial. The optimization for registration is a time-consuming process because it involves many parameters to adjust. In addition, 2D techniques do not require the 3D prior information for performing multi-pose face recognition.

Fischer et al. [10] proposed a method using partial least squares (PLS) for pose-invariant face recognition. They used PLS to compute pairwise pose-independent coupled subspaces. These approaches project face images with different poses into latent spaces, where a pose-independent representation is obtained. However, it assumes that the poses of face images are known.

Takallou et al. [11] presented multiview face recognition based on multilinear decomposition approach and pose subspace. To recognize faces in wide pose variations, a pose-biased distance measure was proposed. The recognition accuracy and the cumulative match characteristic curves confirmed the effectiveness of the proposed method in wide pose variation, even with limited number of training poses.

In this paper, we propose a multi-pose face recognition method which combines Speeded Up Robust Features (SURF) [12] and Gaussian Mixture Model (GMM) [13] classifier. The proposed method includes training and testing phases. In training phase, the proposed method utilizes SURF features to calculate similarity between two images from different poses of the same face. Then, GMM is trained using the robust SURF features from different poses. In testing phase, feature vectors corresponding to the test images are input to all trained models for the decision of the recognized face. Experimental results demonstrate that the proposed method has a good performance for multi-pose face recognition.

The rest of the paper is organized as follows. Section 2 presents the proposed method. Experimental results are demonstrated in section 3. Finally, section 4 draws the conclusion.

## 2 The Proposed Method

System architecture used for the proposed multi-pose face recognition is shown in Fig. 1. Architecture has two phases: training and testing phase. Training phase contains three major steps: feature extraction of known poses, feature selection of different poses, and GMM model training. For each person, SURF is first extracted from face images of known poses. The original set is concatenated by these SURF features of different poses. A subset of the original set is then selected by minimizing the number of redundant features. Finally, face recognition model (GMM) is trained using the SURF features of different poses. Testing phase contains two major steps: feature extraction and classification. In testing phase, feature vectors corresponding to the test images are input to all trained models for finding out the recognized face. This classification is based on the maximum likelihood score. The detail of the proposed method is presented in the following sub-sections.
