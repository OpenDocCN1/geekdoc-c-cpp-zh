
CFA adapts gradient episodic memory techniques by utilizing a static memory buffer to replay a few-shot of base objects. The newly derived gradient update rule adaptively re-weights the base and novel gradients to reduce forgetting. Compared to related GEM-based approaches [Lop17, Cha19a], CFA promotes better knowledge transfer between base and novel classes and can seamlessly integrate with FSOD frameworks without increasing model capacity or inference time.

DeCRCN-UPPR focuses on the design of a detector that refines proposals in a stagewise manner. This is achieved by leveraging predictive uncertainties and careful architectural modifications. Estimating uncertainties provides an extra source of distributional information to reduce forgetting and improve the novel detection performance. During novel training, attention blocks are appended to each R-CNN stage, enabling selective focus on discriminative features for improved classification. Integrating multiple R-CNN stages and attention blocks significantly enhances the detection performance of both base and novel classes.

The introduction of CFA and DeCRCN-UPPR presents valuable contributions to addressing forgetting in G-FSOD. These methods provide innovative strategies for transferring knowledge and improving the performance of novel object detection. The effectiveness of these methods has been demonstrated through experimental evaluations, showcasing their potential to improve the performance of few-shot detectors.

## 6 Regularized-based G-FSOD

In the preceding chapter, both the proposed and discussed G-FSOD approaches operate under the assumption that the base images are available during the novel training phase. However, this assumption may not hold in scenarios with constraints on data sharing and storage, primarily due to increasing privacy concerns surrounding AI models.

This chapter proposes the first Data-Free Knowledge Distillation (DFKD) approach for G-FSOD. Specifically, the statistics of the RoI features from the base model are utilized to generate instance-level features without direct access to the base images. The contribution of this work can be summarized in three aspects. First, the introduction of a standalone lightweight generator. Second, the incorporation of class-wise heads for generating and replaying diverse instance-level base features to the RoI head during the novel data finetuning process. Third, the distinction from conventional DFKD approaches in image classification, which typically involves inverting the entire network to generate base images. Additionally, careful design choices are made in the novel finetuning pipeline to enforce the regularization of the model. The experimental results demonstrate the effectiveness of the proposed approach in significantly reducing the memory requirements for base images while achieving state-of-the-art performance in G-FSOD on challenging benchmarks such as MS-COCO and PASCAL-VOC.

### 6.1 Literature Review

### 6.1.1 Regularization-based Continual Learning Methods

In contrast to the previously discussed replay-based methods in Section 5.1.2, regularization-based methods [Kir16, Alj17, Lee17, Zen17, Liu18b, Cha18, Li16, Jun16, Tri17, Zha20a] take a different approach to address the issue of catastrophic forgetting. Instead of relying on storing or replaying data, regularization-based methods incorporate regularization techniques to retain the knowledge of previous tasks. By adding penalty terms to the loss function, the network parameters are encouraged to remain close to their previous task solutions, ensuring that precious knowledge is preserved while learning new tasks. This approach proves advantageous in situations where there are limitations on privacy or memory resources, as it eliminates the necessity of storing any data related to previous tasks.

Regularization-based methods can be classified into two categories: prior-focused and data-focused approaches. These methods share the common objective of retaining knowledge acquired from previous tasks but differ in prioritizing and utilizing the previous task information. Prior-focused methods [Kir16, Alj17, Lee17, Zen17, Liu18b, Cha18] emphasize the preservation of network parameter values obtained from prior tasks. This is accomplished by incorporating penalty terms into the loss function, which enforces the parameters to remain close to their solutions for previous tasks. In contrast, data-focused methods [Li16, Jun16, Tri17, Zha20a] prioritize conserving the learned data distribution or patterns from past tasks. This is often achieved through generative models, which learn to capture and reproduce the underlying distribution of the data. In this chapter, the focus is directed towards the exploitation of prior-focused methods for G-FSOD. Specifically, the two widely used approaches, namely Elastic Weight Consolidation (EWC) [Kir16] and Memory Aware Synapses (MAS) [Alj18], due to their ease of implementation and established efficacy in retaining prior knowledge during sequential learning tasks.

### Elastic Weight Consolidation

The fundamental concept underlying EWC [Kir16] involves constraining the network parameters according to their significance for previous tasks. This is accomplished by introducing a penalty term into the training loss function, which measures the discrepancy between the current and previous task parameters. The penalty term employed in EWC relies on utilizing the Fisher Information Matrix (FIM), which measures the network loss sensitivity to parameter variations. The FIM is computed as the expected value of the outer product of the gradients of the loss with respect to the parameters. By capturing the curvature of the loss landscape around the optimal parameters, the FIM facilitates understanding of the importance attributed to each parameter.

Formally, the penalty term can be written as:

```
\frac{1}{2}\lambda_{EWC} \sum_i \mathbf{FIM}_i(\Theta_i - \Theta_i^*)^2, \quad (6.1)
```

where \(\lambda_{EWC}\) is a scaling factor to weight the penalty term. \(\mathbf{FIM}_i\) is the FIM for the \(i^{th}\) parameter. \(\Theta_i\) is the current value of the network \(i^{th}\) parameter. \(\Theta_i^*\) is the optimal value of the \(i^{th}\) parameter from the previous task.

### Memory Aware Synapses

In contrast to EWC, MAS [Alj18] makes use of a memory module to store target values of network parameters acquired from previous tasks. Subsequently, MAS incorporates a penalty term that encourages the current parameters to align with the stored target values.

However, MAS is explicitly tailored for MLPs. As a consequence, when employed with alternative network architectures such as CNNs with shared parameters, MAS might necessitate adjustments. In contrast, EWC exhibits compatibility with a diverse range of neural network architectures and loss functions, rendering it adapted for various tasks without being constrained to a specific network architecture.

### 6.1.2 Data-Free Knowledge Distillation

DFKD [Mor15, Yin20, Smi21, Cha21] encompasses a range of approaches with a shared objective of transferring knowledge without relying on storing raw data. DFKD methods focus on distilling and transferring knowledge from a teacher network to a student network by generating synthetic images instead of using original data from the previous tasks. A two-step noise optimization paradigm is prevalent among the commonly reviewed approaches in this area. In this paradigm, a noise vector is initially sampled from a Gaussian distribution and then iteratively optimized using SGD to produce a synthesized image. This optimization process aims to minimize the Kullback–Leibler (KL) divergence between the statistical properties of the synthesized images and the gathered statistics, assuming a Gaussian distribution. Standard data-driven Knowledge Distillation (KD) techniques are applied in the second stage, utilizing the synthetic images generated in the first stage. The goal is to transfer knowledge from the teacher network to the student network in a teacher-student fashion [Sha18, Xu20, Xu21], mitigating the issue of forgetting.

### DeepDream

DeepDream [Mor15] was a pioneering work in the field of Model Inversion (MI) that focused on generating synthetic images by reversing a pre-trained classifier. It was the first of its kind to demonstrate that neural networks trained for classification tasks contain valuable information that can be utilized for image generation. DeepDream achieves this by synthesizing images that elicit strong responses for specific classes at various layers of the model. Specifically, DeepDream revolves around the fundamental concept of visualizing the patterns and features learned by neural networks during their training on extensive datasets. Departing from the conventional usage of neural networks for image classification, DeepDream takes a reverse approach, employing the network to generate images that optimize the activation of specific patterns and features to the maximum extent possible.
