

## 5.1 文献综述

### 5.1.1 广义少样本目标检测

G-FSOD, a sub-discipline of FSOD that seeks the detection of base and novel classes, has been gaining prominence in recent years [Wan20a, Per20, Fan21]. The first two approaches [Wan20a, Per20] have been reviewed in Section 3.3.2 and Section 3.2.2, respectively. While TFA [Wan20a] is considered to mitigate forgetting by performing finetuning on both base and novel classes, ONCE [Per20] addresses the issue in an incremental setting by employing a meta-learning approach with a CenterNet [Dua19] detector. The core concept of ONCE involves meta-learning a class code generator that progressively learns to synthesize a class code for the novel classes. However, none of the methods mentioned above explicitly tackle the catastrophic forgetting of base classes.

In contrast, Retentive R-CNN [Fan21] presents an alternative approach that employs transfer learning to explicitly address the issue of forgetting the base classes. It retains the learned knowledge by leveraging both the pre-trained base model and the novel model for detecting both classes in a student-teacher distillation fashion. Nonetheless, it is important to note that this approach comes with associated computational and memory expenses. Additionally, it increases both the novel training and inference time.

### 5.1.2 基于重演的持续学习方法

A related field focusing similarly on reducing catastrophic forgetting is Continual Learning (CL). Recently, CL approaches have gained recognition in various computer vision tasks, such as image classification and object detection. The main goal of CL methods is to accumulate knowledge from previous problems and quickly learn new tasks without forgetting. There are three main approaches in CL [Lan21a]: replay-based, regularization-based, and parameter isolation methods. Replay-based methods [Reb17, Kam17, Rol19, Ise18, Cha19b, Lan21b, Atk18, Lav18, Ram20, Lop17, Cha19a, Rie19, Alj19] involve storing or generating samples from previous tasks to replay while learning a new task. Regularization-based methods [Kir16, Alj18, Lee17, Zen17, Liu18b, Cha18, Li16, Jun16, Tri17, Zha20a] introduce a regularization term to the objective function to incorporate knowledge from previous tasks without storing data. Parameter isolation methods [Mal18a, Rus16, Mal18b, Ser18, Alj17, Xu18, Ros20] assign separate model parameters to each task to avoid forgetting. However, CL methods have not yet been explored in the context of G-FSOD.

This chapter leverages replay-based methods to mitigate forgetting in G-FSOD. The replay-based continual learning approaches can be divided into three primary categories:

- **Rehearsal methods** [Reb17, Rol19, Ise18, Cha19b, Lan21b] store real samples from previous tasks and replay them while learning new tasks. When training on a new task, these stored samples are combined with the current task data to enhance the diversity of the training set and inject knowledge from past tasks. While rehearsal methods are simple and efficient, they require storing previous task samples, which can be memory-intensive.

- **Pseudo-rehearsal methods** [Kam17, Atk18, Lav18, Ram20] overcome the memory constraint of storing real samples by generating synthetic samples based on the previous knowledge of the model. Instead of saving real samples, these methods utilize generative models like GANs or VAEs to produce synthetic samples that exhibit similar characteristics to the original data distribution. These synthetic samples are then replayed while learning new tasks to reinforce past experiences. While pseudo-rehearsal methods are more memory-efficient than rehearsal methods, their effectiveness relies on the ability of the generative models to accurately capture the underlying data distribution.

- **Constrained optimization methods** [Lop17, Cha19a, Rie19, Alj19] offers an alternative solution to the rehearsal methods above, which may be prone to overfitting the stored sample subset and are constrained by joint training. In contrast, constrained optimization provides more flexibility for backward/forward transfer in continual learning scenarios.

Due to the limited data in G-FSOD, constrained optimization methods are chosen to be further explored to alleviate forgetting in G-FSOD scenarios and avoid overfitting the limited replayed data.

Although in G-FSOD, the model has the advantage of being finetuned with base classes to avoid any performance drop, aligning with the fact that the few-shot samples cannot sufficiently represent the base data distribution, leading to overfitting on the limited examples. This has been demonstrated in previous works [Wan20a, Fan21, Qia21], where better performance is achieved on the base task but with a degradation in the novel task. In this chapter, the aim is to bridge the performance gap between G-FSOD and FSOD. Specifically, the goal is to develop a constraint optimization method to alleviate catastrophic forgetting without hindering the performance of novel classes.

### 5.1.3 目标检测的不确定性估计

Predictive uncertainties, as described in the literature [Ken17, Gaw23], are commonly divided into aleatoric and epistemic uncertainties. Aleatoric uncertainty pertains to the inherent variability in the data, such as sensor noise, and is typically managed by incorporating it as learnable parameters associated with the model’s predicted outputs. In the context of OD, these parameters can specifically account for aleatoric uncertainty related to class probabilities or bounding box coordinates, as demonstrated in previous research [Kra19, Har20].

Epistemic uncertainty, conversely, encompasses uncertainty arising from limited knowledge or a scarcity of training data. In OD, addressing epistemic uncertainty often involves integrating dropout techniques during the model training phase [Nit14], such as the approach employed in Bayesian YOLO and BayesOD [Kra19, Har20]. During training, a subset of neurons is randomly deactivated, effectively creating an ensemble of models. By analyzing the variation among predictions generated by these diverse models, one can approximate the level of epistemic uncertainty within the model. Monte Carlo Dropout (MC-Dropout) [Gal16] extends this method during inference by performing multiple forward passes with dropout enabled and subsequently averaging the resulting predictions. It is important to note that epistemic uncertainty tends to be more pronounced, particularly when dealing with the challenge of learning novel classes with only limited labeled instances.

Nevertheless, it is worth highlighting that while predictive uncertainties have found application in conventional OD settings [Kra19, Har20, Fen18, Wir19], they have yet to be systematically addressed in the context of Few-Shot Object Detection (FSOD) or Generalized Few-Shot Object Detection (G-FSOD) scenarios.

## 5.2 基于约束的微调方法

### 5.2.1 重新审视基于 GEM 的算法

Drawing inspiration from gradient-based replay-based CL approaches [Lop17, Cha19a], the proposed approach, known as CFA, modifies the search strategy to discover optimal parameters that enhance generalization across the base and novel tasks. This method offers two advantages: it does not require specific data augmentations or model modifications and can be easily integrated into various detectors regardless of their architecture. Specifically, CFA regularizes the gradient update using a subset of the base dataset stored in the episodic memory, similar to the approach taken in A-GEM [Cha19a].

Episodic memory-based approaches [Lop17, Cha19a, Rie19, Alj19] mitigate catastrophic forgetting by maintaining an episodic memory, denoted as M. These approaches prevent an increase in losses for previous tasks and facilitate a decrease in losses, resulting in positive backward transfer. Meaning that the performance on previous tasks can be improved while learning new ones. Instead of optimizing for all samples in the episodic memory as originally proposed [Lop17], A-GEM [Cha19a] ensures that the average episodic memory loss does not increase over a mini-batch of samples from the episodic memory.

