We evaluate the impact of different training poses in face recognition. In Fig. 3, the Cumulative Match Curve (CMC) shows how the training poses selection can influence the recognition rate for the proposed method. Fig. 3a depicts that training sets {22.5°, 67.5°} and {0°, 45°, 90°}, from CMU-PIE database, yield approximately similar result in recognition rate because of their comparable pose range coverage. Fig. 3b illustrates that selecting {70°, 90°} as training poses, from FacePix database, reduces the recognition rate compared with other different training poses.

# Table 1. Multi-pose face recognition result on CMU-PIE and FacePix database

| Database | Training poses [11] | Proposed | Test poses |
| :--- | :--- | :--- | :--- |
| CMU-PIE | 0', 45', 90' | 98.8% | 95.3% | -90', ..., +90' |
| | 0', 45' | 91.2% | 91.8% | -90', ..., +90' |
| | 22.5' | 90.4% | 93.3% | -45', ..., +45' |
| | 0' | 85.4% | 93.8% | -45', ..., +45' |
| FacePix | 0' 30' 60' 90' | 93.8% | 92.5% | -90', ..., +90' |
| | 0' 30' 60' | 92.1% | 92.3% | -80', ..., +80' |
| | 15' 45' 75' | 90.5% | 91% | -90', ..., +90' |
| | 15' 45' | 91% | 91.6% | -75', ..., +75' |
| | 0' 45' | 92.5% | 92.8% | -75', ..., +75' |
| | 0' | 87.1% | 90.2% | -45', ..., +45' |

![](bbox=[0.12, 0.5, 0.48, 0.69])

![](bbox=[0.52, 0.5, 0.9, 0.69])

# Fig. 3. CMC curves of different database

# 4 Conclusion

In this paper, an effective multi-pose face recognition using SURF and GMM classifier has been proposed. The proposed method includes training phase and testing phase. In training phase, to pick out the robust features, the proposed method utilizes SURF features to calculate similarity between two images from different poses of the same face. Face recognition model is trained using the robust SURF features from