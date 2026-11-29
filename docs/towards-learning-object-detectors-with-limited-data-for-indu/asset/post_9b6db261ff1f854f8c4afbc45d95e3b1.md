
## DeepInversion

DeepInversion [Yin20] seeks to generate images that, when fed into a trained neural network, produce desired activation responses. This is accomplished by refining the input image through an optimization process that minimizes the discrepancy between its representation in the network and a target representation. The optimization process entails iteratively adjusting the pixel values of the input image to align it with the target representation. Specifically, the backpropagated gradients are utilized to modify the image to encourage the desired activation patterns in the network. DeepInversion employs a loss function comprising two main elements [Yin20]: a misclassification loss and a regularization loss. The misclassification loss encourages the network to classify the generated image as a specific target class. Meanwhile, the regularization loss promotes smoothness and naturalness in the resulting image, preventing excessive noise or unrealistic features. By iteratively optimizing the input image based on these loss components, DeepInversion aims to discover an image that can activate the desired neurons or layers within the network while maintaining high fidelity.

## Always Be Dreaming

Always Be Dreaming (ABD) [Smi21] was the first DFKD in a class-incremental setting. ABD comprises three main components. First, a modified cross-entropy loss that prevents the model from biasing the feature embeddings towards the new classes. Specifically, the cross-entropy loss is computed locally across the new class linear heads without considering the past class linear heads. This ensures that the model does not learn to separate classes based on their domain. Second, ABD minimizes the feature drift over previous task data. Due to the utilization of distillation images originating from a domain distinct from that of the present task images, an issue of feature domain bias arises. To address this, an importance-weighted feature distillation is proposed to reinforce important components of past task data while allowing less important features to adapt to the new task.

## DIODE

While the previous approaches tackle the DFKD for the image classification task, DIODE [Cha21] proposed a non-class incremental approach for OD. DIODE consists of two primary components. Firstly, it incorporates a wide range of differentiable augmentations to improve the quality of images and enhance the efficacy of KD. This ensures that the semantic information in inverted images remains consistent despite the augmentations applied, resulting in images that align with natural images [Cha21]. Secondly, DIODE introduces a novel automated scheme for sampling bounding boxes and categories during image synthesis. This enables the generation of a substantial quantity of images that contain objects with diverse spatial distributions and categories. These generated images facilitate the process of DFKD from a teacher object detector to a student detector [Cha21]. The student detector is trained from scratch, starting with no prior information.

Despite DIODE [Cha21] successfully applying MI in the context of OD, it cannot be directly extended to G-FSOD due to a specific limitation. Like other existing works in DFKD, DIODE relies on the statistics of BN layers, which are pre-trained on detection datasets. However, in G-FSOD, the backbone network is pre-trained on ImageNet [Rus15] and kept frozen except for the last residual block during training. It is important to note that unfreezing the earlier backbone layers would change the mature pre-trained parameters and potentially decrease overall performance. Consequently, the running means and variances in the BN layers would no longer accurately represent the underlying base data distribution.

Two main challenges are highlighted at this point. Firstly, performing DFKD in G-FSOD with most of the backbone and all BN layers are frozen. Secondly, in contrast to image classification, the presence of multiple instances per image and the RPN make it difficult to invert the model prior to the RoI-head. Otherwise, generating bounding boxes for the synthesized images would be necessary, resulting in higher complexity and significantly increased computational and memory overhead.

![](img/555f3fbdcea60d0a63981aa7083bf6bc_134_0.png)

## 6.2 The NIFF Framework

The objective is to develop a G-FSOD pipeline capable of learning novel classes with limited data while considering the privacy and memory limitations. In this section, the proposed approach Neural Instance Feature Forging (NIFF) is presented, comprising two stages: (1) Training a lightweight standalone feature generator, and (2) Conducting novel training using distillation between the base and novel RoI-heads with the trained generator. The abstract concept of the proposed method in comparison to the conventional DFKD approaches is depicted in Figure 6.1.

### 6.2.1 Feature Generator Training

In the initial stage of NIFF, a standalone feature generator is trained by aligning the class-wise statistics at the RoI-head. Subsequently, in the second stage, features are synthesized from the trained generator during novel training to mitigate forgetting. This section provides an in-depth description of the first stage, focusing on the design and training of the generator.

![](img/555f3fbdcea60d0a63981aa7083bf6bc_135_0.png)

Figure 6.2: Illustration of the first NIFF stage involving the feature generator training. Left: An emphasis on the specific locations where feature statistics are collected through the utilization of data watchers. Right: A depiction of the generator training pipeline and the relevant architectural details.

### Gathering Base Statistics

Considering the frozen state of the BN layers in G-FSOD models, an alternative method is required to obtain meaningful statistics, such as running means and variances, for the base RoI features. Instead of class-agnostic statistics, class-wise statistics are gathered to provide finer control over the number and class of generated features. This design choice compensates the sparser and harder classes in the base dataset through class conditional generation. To achieve this, the introduction of a data watcher block is proposed. Specifically, the data watcher block performs average pooling on the spatial dimensions of the input feature maps and records class-wise mean \(\mu_c\) and variance \(\sigma_c^2\) vectors, along with the sample size \(n_c\). The statistics are updated using combined mean and corrected variance operations as follows:

\[
\hat{\mu}_{c,t} = \frac{\hat{n}_{c,t-1}\hat{\mu}_{c,t-1} + n_{c,t}\mu_{c,t}}{\hat{n}_{c,t-1} + n_{c,t}}, \tag{6.2}
\]

\[
\sigma_{c,t}^2 = \frac{(\hat{n}_{c,t-1}-1)\hat{\sigma}_{c,t-1}^2 + (n_{c,t}-1)\sigma_{c,t}^2}{\hat{n}_{c,t-1} + n_{c,t} - 1} + \frac{\hat{n}_{c,t-1}n_{c,t}(\mu_{c,t} - \hat{\mu}_{c,t-1})}{(\hat{n}_{c,t-1} + n_{c,t})(\hat{n}_{c,t-1} + n_{c,t} - 1)}. \tag{6.3}
\]

At each iteration step, t, the running estimate is denoted by (\(\hat{.}\)). In order to enforce a greater diversity in the forged features, the decision is made to position data watchers at various layers within the RoI-head, specifically before the frozen BN layers and after the activations, as illustrated in Figure 6.2 (left). The number of data watchers determines the level of restriction on the forged features. To achieve this, additional data watchers are placed both before and after the softmax layer. These collected statistics should accurately represent a strong prior distribution of the base RoI features.

It is important to emphasize that once the statistics are collected for the base classes, the data is no longer accessible or stored. As a result, the model containing the underlying base statistics can be treated as a black box, preserving data privacy and enabling the sharing of the model with different parties without the need to share or store the data. Moreover, relying solely on the running averages of the RoI statistics leads to information loss, particularly since only RoI pooled features of fixed shape are utilized, making the reconstruction of the training data challenging. NIFF requires even fewer statistics than previous methods like DIODE [Cha21] which employs backbone statistics and, therefore, cannot reconstruct an entire image.

### Generator Architecture

The gathered means and variances of the RoI features are leveraged to train the feature generator using SGD. In the right side of Figure 6.2, a proposed lightweight architecture of the generator is presented. It starts with a linear layer that maps the input noise vector z \(\in \mathbb{R}^{100}\) to \(\mathbb{R}^{392}\), which is then reshaped to \(\mathbb{R}^{8 \times 7 \times 7}\). Subsequently, the reshaped input is passed through five sequential convolutional blocks, each containing 2D convolutional layers with 8 channels and a kernel size of 3 \(\times\) 3. To output class-wise features f_c \(\in \mathbb{R}^{1024 \times 7 \times 7}\), a number of |C_l| 1 \(\times\) 1 convolutional blocks are appended. Synthetic features for
