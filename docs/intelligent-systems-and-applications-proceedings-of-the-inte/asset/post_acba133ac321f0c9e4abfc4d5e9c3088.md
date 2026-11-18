
Step 9: After extracting secret data from the difference of each block, calculate the original pixel group \( G_i(k=1, 2, 3, 4) \) for each block \( B \), with \( P_3'-q_3', P_2'-p_2', d_1+p_1=p_5'-d_4, d_2+p_2=p_4'-d_3, d_3+p_3=d_1-p_1, d_4+p_4=d_2-p_2 \) and \( P_5'-P_3'=d_4 \).

Step 10: After the difference of each block \( B \) is restored to the original pixel, adjust the pixels marked as underflow/overflow to obtain original image \( I \).

## 4 Experimental Results

The results of this study will be explained and analyzed. Over the experiment, secret data in Phase 1 is binary string \( S_1 \) consisting of randomly generated 0 and 1, and secret data in Phase 2 is quinary string \( S_2 \) consisting of randomly generated 0, 1, 2, 3 and 4 converted from binary numbers.

### 4.1 Hiding with Histogram Modification in Phase 1

This paper, after extracting the difference calculated in each group using the method of histogram modification, carries out histogram statistics and modification, and then hides secret data in the peak position, which is referred to as “Ours(Phase 1) method”. The image quality and payload of Ours(Phase 1) method for sixteen \( 512 \times 512 \) test images are presented in Table 1, where all the stego-images retain good quality, with the average PSNR value reaching up to 49.31 dB and the payload being around 0.2180 bpp.

Table 1. The image quality measured in PSNR values and embedding capacity(bit per pixel) under the Ours(Phase 1) method

| Test-image | PSNR (dB) | Embedding Capacity (bit per pixel) | Payload(bpp) |
| :--- | :--- | :--- | :--- |
| Lena | 49.0572 | 38,896 | 0.1483 |
| Baboon | 48.8003 | 12,973 | 0.0494 |
| Barbara | 48.9775 | 30,914 | 0.1179 |
| Pepper | 49.0166 | 34,484 | 0.1315 |
| Bird | 49.6813 | 95,742 | 0.3652 |
| Goldhill | 48.9466 | 28,032 | 0.1069 |
| Test map | 49.0073 | 32,877 | 0.1254 |
| Washsat | 53.9916 | 135,685 | 0.5185 |
| Charriot | 49.1650 | 42,602 | 0.1625 |
| Squirrel | 49.1334 | 45,754 | 0.1745 |
| Des glacieres | 48.8731 | 20,109 | 0.0767 |
| Ink painting | 49.1774 | 50,123 | 0.1912 |
| Shell | 49.2724 | 34,194 | 0.1304 |
| Tableware | 49.1241 | 45,221 | 0.1725 |
| Head | 49.7098 | 71,074 | 0.2711 |
| Cartoon | 46.9970 | 195,835 | 0.7470 |
| Average | 49.3081 | 57,157 | 0.2180 |

Table 1 shows that the cartoon image after Ours(Phase 1) method has the highest payload (0.7470 bpp) because of its simple lines and little level of pixel differences, followed by the Washsat image (0.5185 bpp). Although the cartoon image has a high embedding capacity, there are a lot of pixels equaling 255 and 0, which will cause underflow/overflow problems during secret information hiding, so the pixels will be modified before hiding, making its image quality the lowest in the test images (46.9970 dB). Therefore, the experimental data show that Ours(Phase 1) works better on the smooth Washsat image, not only avoiding underflow/overflow problems, but also possessing a good PSNR of 53.9916 dB.

### 4.2 Comparison between the proposed method and Chang et al. method

It is referred to as Ours(Phase 1 + Phase 2) method in this paper, which uses modular calculation to hide secret data averagely in two stego-images to increase embedding capacity and security. The modular arithmetic used by Ours(Phase 1 + Phase 2) method is characterized by the average hiding of secret data in two stego-images to enhance payload and security in a simple and reversible way. The comparison between Ours(Phase 1) and Ours(Phase 1 + Phase 2) method regarding a significant increase in embedding capacity by an average of about 520,070 bits. Moreover, Ours(Phase 1 + Phase 2) method is to compare with the method of Chang et al. [1] in Table 2 which shows that the experimental value Ours(Phase 1 + Phase 2) method is mainly an improvement to Chang’s method. It can be seen from Table 2 that the average image quality of Ours(Phase 1 + Phase 2) method is approximately 44.1984 dB, less than 1 dB lower than that of the method of Chang et al. Ours(Phase 1 + Phase 2) method makes full use of quinary preprocessing, making the average payload of Ours(Phase 1 + Phase 2) to reach 1.2404 bpp, while the average payload from the experimental results of Chang et al. method is 1.0000 bpp. Therefore, we can see that the embedding capacity has been significantly improved in this study.

| Methods | Ours(Phase1+Phase2) | | | Chang et al.[1] | | |
|---|---|---|---|---|---|---|
| Test-image | PSNR(dB)(Stego1) | PSNR(dB)(Stego2) | Payload (bpp) | PSNR(dB)(Stego1) | PSNR(dB)(Stego2) | Payload (bpp) |
| Lena | 44.0199 | 44.0381 | 1.2404 | 45.1160 | 45.1160 | 1.0000 |
| Baboon | 43.9476 | 43.9452 | 1.2404 | 45.1120 | 45.1310 | 1.0000 |
| Barbara | 44.0147 | 44.0049 | 1.2404 | 45.1230 | 45.1350 | 1.0000 |
| Pepper | 44.0197 | 44.0027 | 1.2404 | 45.1120 | 45.1150 | 1.0000 |
| Washsat | 44.7771 | 45.2145 | 1.2404 | 45.5559 | 45.3927 | 1.0000 |
| Average | 44.1558 | 44.2411 | 1.2404 | 45.2038 | 45.1779 | 1.0000 |

### 4.3 Comparison between Ours(Phase 1 + Phase 2) and other multiple stego-image methods

This section will analyze and discuss the experimental results of other multiple stego-image techniques[1][5][6]. Comparison in average image quality and embedding capacity between Ours(Phase 1 + Phase 2) and the existing methods is shown in Table 3, including Chang et al. [1] (45.12 dB), Lee et al. [5] (52.39 dB), Lee et al. [6] (49.63 dB), and Ours(Phase1+Phase2) (44 dB). The method of Lee et al. [5] performs well on image quality, but default rules must be followed on secret information hiding, so some pixels cannot hide secret data, resulting in payload decline. The method of Lee et al. [6] exhibits good performance on both payload and image quality, but the fly in the ointment is the inconvenience caused by cumbersome procedures and rules for hiding secret data evenly between two images. In addition, when a sender transmits a stego-image, he needs to send an additional comparison table for extraction, so it is not practical. The whole method have payloads less than that of Ours(Phase 1 + Phase 2).

Table 3. Comparison in embedding capacity between Ours(Phase 1 + Phase 2) and other methods

| Test-image | Chang et al.[1] PSNR(dB) | Lee et al.[5] PSNR(dB) | Lee et al.[6] PSNR(dB) | Ours (Phase1+Phase2) PSNR(dB) |
| :--- | :--- | :--- | :--- | :--- |
| Lena | 45.116 | 52.390 | 49.630 | 44.029 |
| Baboon | 45.122 | 52.390 | 49.625 | 43.9464 |
| Barbara | 45.129 | 52.390 | 49.620 | 44.0098 |
| Pepper | 45.113 | 52.390 | 49.635 | 44.0112 |
| Payload (bpp) | 1 | 0.75 | 1.07 | 1.159 |

## 5 CONCLUSIONS

Today there are an increasing number of scholars exploring the field of reversible data hiding on multiple stego-images to increase embedding capacity and maintain a certain image quality, while giving security while the stego-images are being transmitted via the open network. This paper calculates the difference between the reference pixel and its adjacent pixels in the block, and hide secret data within in the difference values. The proposed Ours(Phase 1) method uses the characteristics of adjacent pixels to calculate the difference between pixels and hide secret content in the peak point of the differences. Because a considerable number of difference values between adjacent pixels are zeros or around zeros, the number of peak points from difference values is much higher than that of peak points from pixels; thus achieving reversible embedding with enhanced capacity and image quality (to approximately 49 dB). Furthermore, Ours(Phase 1 + Phase 2) method is used to mainly improve the information hiding technique proposed by Chang et al. [1] to increase the embedding capacity up to 1.16 - 1.24 bit per pixel and preserve the image quality as 44.2 dB. Thus this method not only embed considerable data with improved security, but also restore the original image without losses.

## Acknowledgments

This research was partially supported by the Ministry of Science and Technology, Taiwan, R.O.C. under the Grant MOST 103-2221-E-324-015 and 103-2632-E-324-001-MY3.
