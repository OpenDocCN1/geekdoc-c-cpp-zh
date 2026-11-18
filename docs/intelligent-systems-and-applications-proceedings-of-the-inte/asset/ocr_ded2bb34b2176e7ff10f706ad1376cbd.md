# Using a Novel LDA-Ensemble Framework to Classification of Motor Imagery Tasks for Brain-Computer Interface Applications

Ching-Yu Chiu<sup>1</sup>, Chih-Yu Chen<sup>2</sup>, Yang-Yin Lin<sup>3</sup>, Shi-An Chen<sup>3</sup> and Chin-Teng Lin<sup>1,2,3*</sup>

<sup>1</sup>College of Photonics, National Chiao Tung University, Hsinchu, Taiwan<br><sup>2</sup>Institute of Biomedical Engineering, National Chiao Tung University, Hsinchu, Taiwan<br><sup>3</sup>Brain Research Center, National Chiao Tung University, Hsinchu, Taiwan

*ctlin@mail.nctu.edu.tw

**Abstract.** In this paper, we introduce a novel linear discriminate analysis (LDA) ensemble classifier utilizing the Mindo as a brain-computer interface (BCI) device to deal with the problem of motor imagery classification. With regard to the composition of the proposed system, we combine filter bank, sub-band common spatial pattern (SBCSP), LDA together for extracting features of EEG data and classifying the motor imagery with left or right states. In addition, we also employ a gradient descent (GD) algorithm to find the best weight associated with probability fusion function. This novel architecture not only boosts the accuracy of classification but maintains the computational efficiency of the system. Therefore, the proposed LDA-ensemble framework is able to be satisfied with each subject as demonstrated in Section III.

**Key words:** brain-computer interface (BCI), motor imagery, classification, linear discriminate analysis (LDA)

# 1. Introduction

It has long been known that brain activity produces electrical and magnetic activity. Therefore, sensors can detect different types of changes in electrical or magnetic activity at different times over different areas of the brain. Brain-computer interface (BCIs) measure brain activity and produce control signals that reflect the user’s intent [1].

Electroencephalography (EEG) is the measurement and recording of brain electrical signals using sensors arrayed across the scalp. Measuring brain activity is a critical first step for brain-computer communication. However, a BCI system can detect and classify specific patterns of activity in the ongoing brain signal that are associated with specific tasks or events. What the BCI user has to do to yield these patterns is determined by the mental strategy of the BCI system employs. The mental strategy determines to produce brain patterns depending on BCI system. The most common mental strategies are selective attention and motor imagery [2–4].