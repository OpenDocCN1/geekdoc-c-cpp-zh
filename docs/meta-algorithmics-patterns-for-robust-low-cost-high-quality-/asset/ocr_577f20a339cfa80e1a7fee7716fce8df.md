robust for the segmentation of additional implant types, should they be added in the future. The processing time, however, as the main design consideration, was in fact reduced by 54.8%.

# 8.4.2 Speech Recognition

The final example uses the Best Engine with Differential Confidence or Second Best Engine pattern originally introduced in Section 6.3.8 for an automatic speech recognition (ASR) task. The schematic of the system is provided in Figure 8.13.

For this problem, three commercially available ASR engines were fed voice data associated with call center tasks: predominantly numbers, menu options, names, and addresses. The first and second most accurate engines were two well-known ASR engines in optimized configuration, while the third most accurate engine was the first of these two engines used in a high-speed configuration. Accuracy was determined simply from the ratio of ASR errors

![](bbox=[0.22, 0.36, 0.78, 0.8])

Figure 8.13 Best Engine with Differential Confidence or Second Best Engine second-order meta-algorithmic pattern, run-time phase only. The training phase—omitted from the diagram—was used to determine the threshold value of 0.19. The Best Engine is the ASR engine with the overall highest accuracy in the call system task