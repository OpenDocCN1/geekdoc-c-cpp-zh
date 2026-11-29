![](bbox=[0.17, 0.12, 0.89, 0.24])

Figure 3.2: Examples from the MS-COCO dataset. Note that the segmentation mask is used for better visualization and is not utilized in this work.

the MetaYOLO framework for a support-query branch architecture similar to Attention-RPN. In base training, the architecture removes localization features to avoid interfering with class margins. It uses a fully connected layer to separate these features and maximize the class margin. During fine-tuning, the margin should be decreased to reconstruct novel classes using trained base features. To accomplish this, the discriminability of the prototypes is reduced via online data augmentation, which involves removing pixels that correspond to high gradient values. The model balances the class margin by maximizing margins during backpropagation and minimizing them during the forward pass.

# 3.4 Datasets

In FSOD and G-FSOD benchmarks, the two most commonly utilized datasets are: MS-COCO [Lin14] and PASCAL-VOC [Eve10].

# 3.4.1 MS-COCO Dataset

The MS-COCO [Lin14] dataset is a widely utilized and influential benchmark dataset in the field of computer vision. It offers a vast and diverse collection of images, encompassing 80 different categories, which serves as a valuable resource for advancing research in object recognition, detection, segmentation, and captioning. The dataset consists of an extensive set of 330k images, obtained from diverse sources like the internet and professional photographers, ensuring a wide range of visual contexts and scenarios. Various examples are