the results for two-stage FSOD methods [Che18a, Wan19c, Yan19, Wan20a, Wu20a, Xia20, Qia21] and their performance on the PASCAL-VOC dataset. The proposed FSRN achieves considerable improvements as a dense meta-detector across different shot settings. Furthermore, compared to sparse meta-detectors [Yan19, Wan19c, Xia20], FSRN demonstrates competitive performance.

# Model Complexity

To evaluate the model complexity, we compare the proposed FSRN model to its two-stage contrastive meta-detector counterpart, Attention-RPN [Fan20], in terms of:

+   Number of parameters: The number of model parameters is an important metric as it reflects the capacity and complexity of the model as well as its memory footprint. The parameters are the biases and weights. However, the size of the model and the amount of computation needed are likewise directly correlated to the number of parameters. Models with high parameters count need more computing power for training and inference, which could result in longer training durations and larger memory footprints.

+   FLOPS: An essential indicator for gauging computational efficacy is FLOPS. It calculates the floating-point operations per second such as matrix multiplications, convolutions, activation functions, and pooling. Additionally, FLOPS aids in identifying the processing requirements and hence choosing the best hardware for training or inference. The FLOPS capabilities of various hardware accelerators, such as GPUs and Tensor Processing Units (TPUs), vary. Knowing the FLOPS of a model can assess if a particular hardware device can handle the computational workload efficiently. FLOPS can also guide model optimization initiatives. Models with fewer FLOPS can be more embedded-friendly, allowing for quicker training and inference times and using less energy.

+   Inference time: The inference time per image is computed on a single GPU for the 10-shot MS-COCO setting.