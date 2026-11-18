# 6 Experiment Results

This section analyses the accuracy of STD-DE and efficiency of naïve search and best division search based on STD-DE.

# 6.1 Errors of Distortion Estimation

We userrors of distortion estimation which is defined as |a-b|/b *100% for an observation point to observe accuracy of STD-DE, where a is the distortion by ourestimationand b is actual distortion. By definition, little errors of distortion estimation mean that distortion estimation by STD-DEis close to actual distortion.This experiment selected 150 frames of 11 kinds of sequences (width of 352 and height of 288), including Bridge-far (CIF) · Bus (CIF) · Container (CIF) · Flower (CIF) · Hall (CIF) · Mobile (CIF) · Mother-daughter (CIF) · News (CIF) · Silent (CIF) · Tempete (CIF) and Waterfall (CIF). Fig. 8 shows that the average errors of distortion estimation for these sequence are less than 2%, meaning that STD-DE can accurately estimate distortion of zero padding.

![](bbox=[0.156, 0.443, 0.856, 0.725])

Fig. 8 Average errors of distortion estimation in 11 kinds of sequences padded zeros horizontally