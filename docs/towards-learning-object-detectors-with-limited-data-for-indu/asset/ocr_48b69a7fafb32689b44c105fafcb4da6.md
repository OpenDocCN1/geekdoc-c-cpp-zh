# 7 Towards Efficient Dense Meta Detectors

This chapter seeks to design more embedded-friendly meta-detectors without significantly sacrificing the detection performance. Following that, a thorough investigation is conducted on the commonly used sparse meta-detector, Attention-RPN [Fan20], and two evaluation metrics are proposed to assess the knowledge transfer capability of meta-based detectors for new tasks. The chapter then introduces our dense meta-detector, FSRN [Gui23a], which addresses the observed limitations and provides a more efficient and embedded-friendly meta-detector solution. Lastly, extensive experiments and ablation studies are performed to evaluate the performance of the proposed framework.

# 7.1 Analyzing Sparse Meta-Detectors

To determine the causes behind the performance gap between one-stage (dense) and two-stage (sparse) meta-detectors, we begin this section by examining a meta sparse detector called Attention-RPN [Fan20]. The adoption of this model is attributed to the fact that the fusion of support and query takes place early on before the RPN, allowing us to assess the RPN component independently as a dense meta-detector.

While the discriminability of the detector is evaluated by computing the average precision on the base classes (referred to as bAP), this alone does not sufficiently pinpoint the bottlenecks that impede successful knowledge transfer from base to novel classes. To effectively assess the transferability of knowledge from base to novel classes, two straightforward metrics are introduced.