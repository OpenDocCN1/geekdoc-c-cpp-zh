
| | Support | Query | AP | AP50 | AP75 | AR |
|---|---|---|---|---|---|---|
| A | Source Only | Source Only | 23.5 | 34.0 | 25.7 | 49.0 |
| B | + Color Jittering | + Color Jittering | 26.3 | 38.3 | 27.9 | 59.0 |
| C | + Gaussian Blur | + Gaussian Blur | 26.8 | 39.9 | 30.0 | 58.1 |
| D | + Gaussian Noise | + Gaussian Noise | 29.3 | 43.8 | 31.9 | 59.2 |
| E | | + VOC Background | 30.2 | 44.3 | 32.6 | 57.6 |
| F | + Feature Noise | | 30.4 | 44.8 | 33.4 | 63.1 |
| G | + CFCE Loss | | 31.2 | 45.8 | 34.0 | 61.0 |

## B.4.4 Ablation Experiments

### Meta-Testing via DR

Table B.3 presents various experiments conducted to examine the impact of different proposed augmentations during meta-testing. The network used in all experiments is meta-trained on the source and few-shot target domain data. The experiments start from source-only meta-testing (configuration A), and the augmentations are incrementally applied with the results reported. First, color jittering in configuration B leads to a significant AR improvement of 10 points, indicating a notable decrease in false negatives and an AP improvement of 2.2 points. Introducing Gaussian blur (C) further improves the AP by 0.6 points but slightly deteriorates the AR by 0.9 points. Adding Gaussian noise (D) enhances the AP by 2.5 points and improves the AR by a surplus of 1.1 points, demonstrating the importance of pixel-level perturbations in enhancing model robustness to simple distortions. Next, in configuration E, adding PASCAL-VOC background augmentation on the query images results in an improved AP. Feature-level augmentations in configuration F slightly increase the AP, with their main impact reflected in the high AR. Finally, the best result in our experiments is achieved by adding the CFCE loss, boosting the AP by 0.8 points and slightly reducing the AR to 61, which is close to the oracle AR of 62.7. We have also observed that the introduced contrastive loss and feature-level augmentation stabilize the meta-testing process while reducing the number of false negatives and positives.

### Cross-Domain Training

Table B.4: An investigation into cross-domain training settings in both the meta-training and meta-testing phases on the T-Less dataset is conducted. The Attention-RPN [Fan20] serves as the baseline for all experiments. $\sqrt{Few}$ indicates the presence of few-shot samples from the base task in the target domain. The rows highlighted in gray indicate the use of our proposed DR approach.

| Support Source | Support Target | Query Source | Query Target | Meta-Testing | AP | AP50 | AP75 | AR | 5-shots AP | AP50 | AP75 | AR | 10-shots AP | AP50 | AP75 | AR |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| $\checkmark$ | | $\checkmark$ | | | 1.7 | 3.0 | 1.8 | 4.1 | 6.1 | 10.1 | 6.5 | 13.3 | | | | |
| $\checkmark$ | $\checkmark$ | $\checkmark$ | $\checkmark$ | Source Only | 6.8 | 12.6 | 6.9 | 19.9 | 10.2 | 16.0 | 11.6 | 21.9 | | | | |
| $\checkmark$ | $\checkmark_{Few}$ | $\checkmark$ | $\checkmark_{Few}$ | | 12.9 | 22.1 | 13.0 | 35.2 | 23.5 | 34.0 | 25.7 | 49.0 | | | | |
| $\checkmark$ | $\checkmark_{Few}$ | $\checkmark$ | $\checkmark_{Few}$ | | **17.4** | **26.5** | **18.9** | **39.9** | **31.2** | **45.8** | **34.0** | **61.0** | | | | |
| $\checkmark$ | $\checkmark$ | $\checkmark$ | $\checkmark$ | Target Only | 38.3 | 54.7 | 43.0 | 56.5 | 48.7 | 65.2 | 55.0 | 64.6 | | | | |
| $\checkmark$ | $\checkmark_{Few}$ | $\checkmark$ | $\checkmark_{Few}$ | | 37.5 | 50.8 | 42.5 | 53.9 | 51.7 | 68.4 | 58.7 | 62.7 | | | | |
| $\checkmark$ | $\checkmark_{Few}$ | $\checkmark$ | $\checkmark_{Few}$ | | 39.9 | 54.0 | 44.6 | 58.9 | 48.3 | 62.4 | 53.7 | 66.1 | | | | |
| $\checkmark$ | $\checkmark_{Few}$ | $\checkmark$ | $\checkmark_{Few}$ | | **39.9** | **55.2** | **44.6** | **62.9** | **49.2** | **65.0** | **54.6** | **69.7** | | | | |

Table B.4 explores different cross-domain settings to analyze existing domain gaps in meta-training and meta-testing. The proposed DR approach is selectively applied in the highlighted rows of Table B.4. The following deductions are made.

Firstly, the domain gap can be significantly reduced by the existence of target-domain samples for novel classes, even in cases where no target-domain samples were seen during meta-training. Secondly, the MDTS in meta-training remains beneficial regardless of the samples seen during meta-testing. Rows 3, 4, 7, 8 in Table B.4 demonstrate that the model achieves higher AR than the oracle under the 5-10-shot settings, higher AP under the 5-shot setting, and an AP close to the oracle under the 10-shot setting. Thirdly, applying the DR approach during target-only meta-testing improves performance compared to the oracle in 5-shot settings (AR and AP) and 10-shot settings (AR).

![](img/555f3fbdcea60d0a63981aa7083bf6bc_253_0.png)

Figure B.4: Qualitative results comprising the three model variants meta-trained on source, MDTS-Aug, and MDTS using the 10-shot setting on the T-Less dataset.

However, it is essential to note that the assumption of having target domain samples during meta-testing may not be valid in many real-world applications, where differences in background, camera sensor, or simulation-to-real domain gaps are common. Additionally, frequent finetuning of the pre-trained model on new domains, such as when installing a new camera or encountering environmental changes, may not be practical.

## B.5 Qualitative Results

Qualitative results of the three proposed model variants are depicted in Figure B.4. The results showcase various success and failure scenarios.

## B.6 Discussion

This thesis chapter introduces and addresses the new and challenging problem of Zero-Shot Domain Adaptation for Few-Shot Object Detection (ZDA-FSOD). This task involves scenarios where only a limited number of source domain data shots are available, where target data is either completely absent in the base task or accessible only with a few shots.

To tackle this novel problem, the adoption of a meta-learning paradigm led to the proposal of several techniques. One of the key contributions was using Domain Randomization through pixel-level and feature-level augmentations. This approach allowed the proposed method to effectively handle various domain gaps without relying on external tools such as blenders or game engines.

The MDTS was introduced, significantly improving the performance of the meta-trained models. By exposing the network to both source and target domain data during meta-training, better generalization to unseen domains in the meta-testing phase was observed.

A novel contrastive loss called CFCE loss was introduced to ensure semantic consistency between foreground and background embeddings. This loss encourages foreground query proposals to be close to positive class features while being pushed away from negative ones, ensuring a more robust feature representation.

Another important contribution was the feature-level class embedding augmentation. During each iteration in the meta-testing phase, a latent vector was sampled from a Gaussian distribution drawn from the available support features, serving as the class embedding. This feature-level augmentation strategy improved the robustness of the class embeddings during inference.

Extensive experiments on two challenging domain gaps demonstrated the effectiveness of the overall approach. The meta-detector exhibited impressive performance, successfully generalizing to unseen domains even when no target domain data for the novel classes were available during both meta-training and meta-testing.

The proposed method is believed to benefit numerous practical, real-world robotic autonomous systems, and further research is encouraged on tackling domain shifts when learning novel objects in unseen domains.

- Band 1
  JONATHAN BALZER
  Regularisierung des Deflektometrieproblems Grundlagen und Anwendung.
  ISBN 978-3-86644-230-6

- Band 2
  IOANA GHETA
  Fusion multivariater Bildserien am Beispiel eines Kamera-Arrays.
  ISBN 978-3-86644-684-7

- Band 3
  STEFAN BRUNO WERLING
  Deflektometrie zur automatischen Sichtprüfung und Rekonstruktion spiegelnder Oberflächen.
  ISBN 978-3-86644-687-8

- Band 4
  JAN WASSENBERG
  Efficient Algorithms for Large-Scale Image Analysis.
  ISBN 978-3-86644-786-8

- Band 5
  MARTIN GRAFMÜLLER
  Verfahrensfortschritte in der robusten Echtzeiterkennung von Schriftzeichen.
  ISBN 978-3-86644-979-4

- Band 6
  JÜRGEN BRAUER
  Human Pose Estimation with Implicit Shape Models.
  ISBN 978-3-7315-0184-8

- Band 7
  MARKUS MÜLLER
  Szeneninterpretation unter Verwendung multimodaler Sensorik und Salienzmaßen.
  ISBN 978-3-7315-0240-1

- Band 8
  ROBIN GRUNA
  Beleuchtungsverfahren zur problemspezifischen Bildgewinnung für die automatische Sichtprüfung.
  ISBN 978-3-7315-0313-2

- Band 9
  THOMAS STEPHAN
  Beitrag zur Unterwasserbildrestauration.
  ISBN 978-3-7315-0579-2
