
- Improves the resilience and dependability of the models. Exposing models to various distributional shifts during training can capture and generalize underlying patterns and concepts that remain consistent across different environments. As a result, these models become better equipped to handle variations in data distribution, noise, and other factors encountered during deployment.

- Facilitates knowledge transfer across diverse domains. Models trained using DG can serve as a foundation for various downstream tasks, significantly saving time and resources. For instance, a model trained on various indoor scenes could be employed in tasks such as object detection, even in previously unseen environments.

This chapter presents and tackles the challenging task of ZDA-FSOD. Specifically, the assumption is that neither images nor labels of the novel classes in the target domain are available during training. A two-fold approach is proposed for solving the domain gap. Firstly, a meta-training paradigm is leveraged, where the domain shift is learned on the base classes, and the domain knowledge is subsequently transferred to the novel classes. Secondly, various data augmentation techniques are proposed to account for all possible domain-specific information within the few shots of novel classes. To ensure that the network is constrained to encode domain-agnostic class-specific representations only, a contrastive loss is proposed. This contrastive loss aims to maximize the mutual information between foreground proposals and class embeddings, while reducing the network bias towards the background information from the target domain. Experimental evaluations conducted on datasets with considerable domain shifts demonstrate that the proposed approach successfully alleviates the domain gap considerably without utilizing labels or images of novel categories from the target domain.

## B.1 Literature Review

The DA methods with limited or no target domain data can be categorized as follows: Unsupervised Domain Adaptation (UDA), DR, and Zero-Shot Domain Adaptation (ZDA).

### B.1.1 Unsupervised Domain Adaptation

UDA [Zha21] thrives when labeled data exists solely in the source domain, while the target domain lacks corresponding labeled samples. The main objective of UDA is to obtain domain-agnostic knowledge by leveraging the labeled data in the source domain. This knowledge aims to capture the common underlying representations across diverse domains and generalize to the target domain without ground-truth labels.

UDA methods employ either feature-level adaptation in latent space or pixel-level adaptation through image-to-image translation techniques. Domain Adaptive Faster R-CNN (DA-FRCNN) [Che18b] combines Faster R-CNN [Ren15] with adversarial training. DA-FRCNN aims to align both the image and instance distributions across domains while utilizing consistency regularization to learn a domain-invariant RPN [Che18b]. Subsequently, several adversarial-based methods have been proposed by other researchers [Zhu19, Wan19b, Sat19, He19, Zha19, Zha20, Che20a], building upon this work.

### B.1.2 Domain Randomization

Alternatively, DR [Zha20b] aims to acquire domain-invariant features by generating images with randomized attributes such as illumination, pose, and background, simulating real-world distributions. In recent years, DR methods have been introduced in robotics applications, including 6D object detection [Sun18], 6D object tracking [Wen20], object localization [Tob17], person detection [Lin20], and segmentation [Dan19]. However, these DR methods typically rely on using a blender or a game engine to generate semi-realistic images, which can be ineffective in terms of time and cost.

### B.1.3 Zero-Shot Domain Adaptation

ZDA [Kod15, Pen18, Wan19a] tackles the more challenging scenario where no labeled data from the target domain is accessible during training. The objective of ZDA is to enable the adaptation of a model, originally trained on a source domain, to effectively perform on a target domain without relying on any labeled samples from the target data. To address this challenge, ZDA approaches utilize auxiliary sources of information, such as domain-specific attributes or additional data, to bridge the gap between the source and target domains.

## B.2 Datasets

Since ZDA-FSOD is a new task, it necessitates using datasets encompassing different domains to assess the performance of the proposed approach. In light of this, datasets were carefully chosen to ensure the availability of distinct domains, enabling a comprehensive evaluation of the effectiveness of the proposed method in addressing the challenges posed by ZDA-FSOD.

### B.2.1 T-Less

T-Less [Hod17] dataset was designed for the OD and pose estimation tasks in industrial settings. Specifically, the T-Less [Hod17] dataset consists of 30 industrial objects without any notable texture, distinct color, or reflectance features. Two different versions of T-Less are available: synthetic rendered images, comprising a total of 50 scenes with approximately 1000 images each, and real images captured from 20 different scenes. The synthetic and real datasets are used as source and target domain data, respectively. It is important to note that the RGB data alone is employed in all experiments.

To adapt the T-Less dataset for FSOD, train and test splits are proposed for both the base and novel classes. The dataset is divided into 19 base classes and 11 novel classes. Additionally, the 20 scenes containing real images are split into 8 training scenes (2, 3, 5, 6, 7, 9, 10, 11, 12), which mainly feature the base classes, while the remaining 12 scenes contain both training and testing scenes for the novel classes. The inference is performed on unseen classes, specifically the 11 novel objects. Inference results are reported using $K = 5,10$-shot settings.

### B.2.2 Ex-Dark

The ExDark [Loh19] dataset is an adaptation of the widely-utilized PASCAL-VOC dataset [Eve10], tailored to tackle the difficulty of object detection in extremely poor illumination conditions. This modification involves reducing the brightness levels of the images to emulate circumstances with minimal illumination, where objects may be barely detectable.

ExDark [Loh19] consists of 12 classes, with 10 classes overlapping with the PASCAL-VOC dataset. To adapt for FSOD, the dataset is partitioned into 7 base classes and 5 novel classes. The novel classes align with the classes present in the PASCAL-VOC dataset, while the remaining classes are categorized as base classes. For testing, only the novel classes within the ExDark test set are used. The reported results are based on the $K = 5,10$-shot settings.

## B.3 Zero-Shot Domain Adaptive FSOD

### B.3.1 Problem Formulation

In ZDA, annotated abundant base target domain data is assumed available. Formally, $X_B = \{X_B^S, X_B^T\}$ and $Y_B = \{Y_B^S, Y_B^T\}$, where $X_B$ are the base training examples with the corresponding annotations $Y_B$. $X^S$ and $X^T$ denote the source and target domain data samples, respectively. Similarly, the $Y^S$ and $Y^T$ are source and target domain annotations, respectively.

In ZDA-FSOD, only a few shots of source domain data are available, represented by the sets $X_N = \{X_N^S\}$ and $Y_N = \{Y_N^S\}$. A harsher constraint is imposed in this work, assuming that the target data is either unavailable in the base task

![](img/555f3fbdcea60d0a63981aa7083bf6bc_241_0.png)

Figure B.1: Left: The framework utilized for the proposed ZDA-FSOD task during the novel task training (meta-training) phase is represented. The network receives the novel source data $X_s^N$ after applying query and support level augmentations. Right: Examples of novel source and query images from the same class (upper row) and the inference stage (lower row). The support images are the same ones used during the meta-training and belong to the source domain.

### B.3.2 Baseline Description

To set up a baseline for the ZDA-FSOD task, the meta-learning based Attention-RPN model [Fan20], which is based on Faster-RCNN [Ren15]. In the Attention-RPN model, a two-stage meta-detector is employed to detect objects in a query image that belong to the same class as the support images. As previously discussed in Section 3.2.2, the RPN is modified to filter out irrelevant object proposals by combining the query and support features. Additionally, the detection head is altered to integrate the query and support feature embeddings through concatenation, followed by an attention mechanism operating at a global, pixel, and patch level. The choice of Attention-RPN [Fan20] as the baseline is motivated by its contrastive training paradigm that encourages better domain-invariant features. Figure B.1 depicts the baseline architecture and our contributions in the meta-testing phase.
