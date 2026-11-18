
C(2i, 2j)=C_i(j), C'(2i+1, 2j)=C_i(j)
C(2i, 2j+1)=C_i(j), C'(2i+1, 2j+1)=C_i(j)   (4)
where 0<=i<=2^{M-1} -1, 0<=j<=2^{N-1} -1.

![](img/207b1156b3e1975e9436d1783250becc_989_0.png)

Fig. 1. Example of embedding steps by FS={C0} and WS={C1, C2, C3}.

Fig. 1 depicts the embedding steps of using FS={C0} and WS={C1, C2, C3} to embed watermarks. In the proposed embedding algorithm, watermarks only embed into LL subimage of the set of WS, as denoted by L(i, j), i,j <= sp. The images or subimages that are modified after embedding watermarks are drawn as gray blocks in Fig. 1. Other wavelet subimages are invariant and those invariant subimages are drawn as white blocks in Figure 1. Since this example embeds watermarks into three wavelet LL subimages L(i, j), i,j <= sp3, the embedded watermark is highly visible. The watermarks can be only embedded into one wavelet LL subimage for slightly visible effect. Moreover, the condition fitting the following criterion in Eq. (5) should be remarked and extra record the information (p, i, j, L(i, j)).

Record(p, i, j, L(i, j)) if (L(i, j) < Lmin) or (L(i, j) > Lmax) or (|maxs(i, j) - Lxs(i, j)| < rgs)   (5)

Therefore, by recording the unrecovered information using extra storage, the embedded watermarks can be perfectly extracted and recovered the original cover image.

### 2.2 Watermark Extracting Algorithm

This section demonstrates the watermark extracting algorithm, in which the original cover image is obtained after extracting the visible watermark image. Excepting the watermarked image W, two sets FS, WS and one parameter rqs should also be provided. The watermarked image W is partitioned to four similar images W_p(0<=p<=3). The forward wavelet transform is applied to each image W_p and we denote L'_p(0<=p<=3) as the LL subimage of 1-level wavelet coefficients.

The proposed watermark extracting algorithm is described as follows.

- 1. Partition the watermarked image W of size 2^{M+2}x2^{N+2} into 4 similar images W_p(0<=p<=3) of size 2^{M+1}x2^{N+1} by Eq. (6)
  W(i,j)=W(2i,2j),
  W(i,j)=W(2i+1,2j),
  W(i,j)=W(2i,2j+1),
  W(i,j)=W(2i+1,2j+1)
  where 0<=i<=2^{M+1}, 0<=j<=2^{N+1}.

- 2. Apply 1-level wavelet transform to W_p(0<=p<=3) to acquire 1-level wavelet LL subimages L_p(0<=p<=3).

- 3. Use the wavelet LL subimage of L_RS and user defined relative quantity shift rqs to calculate the embedded quantity eq by Eq. (7)
  diff = I_max - I_min
  center = (I_max + I_min) / 2
  eq = diff - rqs / 2

- 4. Replace the stored record in Eq. (5) into wavelet LL subimages.

- 5. Extract watermark image M_WS from L_WS and recover L_WS using Eq. (8)
  if (|L_WS(i,j) - L_RS(i,j)| < rqs)
    M_WS(i,j) = 0,
    L_WS(i,j) = L_RS(i,j)
  elseif (L_WS(i,j) - L_RS(i,j) >= rqs and L_RS(i,j) > center)
    M_WS(i,j) = 1,
    L_WS(i,j) = L_WS(i,j) + eq
  elseif (L_WS(i,j) - L_RS(i,j) >= rqs and L_RS(i,j) <= center)
    M_WS(i,j) = 1,
    L_WS(i,j) = L_WS(i,j) - eq

- 6. Apply inverse wavelet transform on L_FS and L_WS to acquire partitioned watermarked images C'_p(0<=p<=3).

- 7. Acquire the recovered cover image C' from C'_p(0<=p<=3) by Eq. (4)

- 8. Acquire the recovered watermark image M from M_WS by Eq. (9)
  M(i,j) = majority(M_WS(i,j))

where majority denotes majority number between M_WS(i,j), and (i,j) denote image indexes with the range of 0<=i<=2^M-1, 0<=j<=2^N-1.

![](img/207b1156b3e1975e9436d1783250becc_991_0.png)

Fig. 2. Example of extracting steps by FS={W0} and WS={W1, W2, W3}.

Fig. 2 depicts the extracting steps of FS={W0} and WS={W1, W2, W3}. In this example, W0 is only referenced to extract watermark from W_p (1<=p<=3). Therefore, W0 is stationary. However, wavelet LL subimages Lp of Wp are checked by Eq. (8) to extract watermark Mp and recover Lp'. The overflow or underflow information, calculated in Eq.(5), is replaced to the wavelet LL subimages in Step 4. Then, applying the extracting algorithm will recover the original cover image and extract the watermark image.

## 3 Experimental Results

This section presents the experimental results of the proposed scheme. All experiments were performed on MATLAB 7.11 on a Notebook with an Intel i7-2677 CPU and 4GB of RAM. Figs. 3(a)-(c) show three test grey images Cameraman, House, and Boat of size 512x512 and Fig. 3(d) shows the binary watermark image of size 128x128. Since the extra record calculated in Eq.(5) is adopted to store extra condition for perfect recovery, the following experiments are performed without using the extra record to demonstrate the performance of our original proposed scheme.

![](img/207b1156b3e1975e9436d1783250becc_992_0.png)

![](img/207b1156b3e1975e9436d1783250becc_992_1.png)

Fig. 4 shows the watermarked images and extracted images, including recovered cover images and recovered watermark images, of applying cover images and the watermark image in Fig. 3. Fig. 4 adopts the user-defined rqs as 40 and the embedded watermarks are clearly recognized in Figs. 4(a)-4(c). Since no extra record is stored in this experiment, the recovered cover image may not always be identical to the cover images in Fig. 3. The embedded watermarks in Figs. 4(a) and 4(b) are clearly erased from the watermarked images and the recovered cover images in Figs. 4(d) and 4(e) are identical to Figs. 3(a) and 3(b), respectively. However, the recovered cover image in Fig. 4(f) is a little different to the original cover image in Fig. 3(c). Table 1 lists the extracted watermark similarity and PSNR values of the recovered cover image corresponding to the rqs value in these three test images. The watermark similarity displays the similarity between the recovered watermark image and original binary watermark image. Higher watermark similarity value leads to better extracted result and watermark similarity has the optimized value of 1. In Table 1, rqs=40 leads to perfect recovery in cover images Cameraman and House. But the recovered watermark image of Fig. 4(c) has a difference of 15 pixels to the original watermark image and the watermark similarity is 16369/16384 = 0.999084. The corresponding recovered cover image quality is 43.4036 dB. When rqs=30, the watermark similarity is lower than the similarity of rqs=40 as listed in Table 1.

Table 1. Experimental results in watermark similarity, PSNR of recovered cover image under two different rqs values.

| test images | rqs value | watermark similarity | PSNR |
| :--- | :--- | :--- | :--- |
| Cameraman | 30 | 1 | ∞ |
| Cameraman | 40 | 1 | ∞ |
| House | 30 | 16362/16384 = 0.998657 | 39.9671 |
| House | 40 | 0 | ∞ |
| Boat | 30 | 16355/16384 = 0.997009 | 37.0547 |
| Boat | 40 | 16369/16384 = 0.999084 | 43.4036 |

![](img/207b1156b3e1975e9436d1783250becc_993_0.png)

Fig. 5. The cropped attack experiment. (a) cropped watermarked image, (b) cropped original cover image, (c) cropped recovered cover image, (d) extracted watermark image.

Fig. 5 shows experimental results of watermarked image suffered from cropped attack. This experiment preserves central area of the watermarked image and then applying the watermark extraction procedure. Fig. 5 shows that the cropped recovered cover image in Fig. 5(c) has only several pixels differing with the cropped original cover image in Fig. 5(b) and the PSNR value is 30.1703dB. The extracted watermark, as shown in Fig. 5(d), has the watermark similarity value 1 to show the best extracted result. This property shows that the proposed scheme is good for resisting cropped attack.

Fig. 6 shows experimental results of watermarked images under Gaussian noise attack. Fig. 6(a) shows the watermarked image of adding Gaussian white noise of mean 0 and variance 0.01. The recovered cover image of Fig. 6(a) is shown in Fig. 6(b) and Fig. 6(c) is the recovered watermark image. Fig. 6 shows that the extracted watermark has good visual similarity of the watermark similarity value being 15653/16384 = 0.954163 and the quality of the recovered cover image being 16.8887 dB. The recovered cover image still has the watermark effect because of the adding noise altering the coefficients I_max and I_min in Eq. (7). Therefore, the recovered cover image is not perfect.

![](img/207b1156b3e1975e9436d1783250becc_994_0.png)

Fig. 6. The Gaussian noise attack experiment, (a) noised watermarked image, (b) recovered cover image, (c) recovered watermark image.

## 4 Conclusion

This paper presents a wavelet-based reversible and visible image watermarking scheme. The scheme partitions a cover image into 4 similar images, in which one is unchanged for referencing and other three are adopted for embedding watermarks. All images are then applied to wavelet transform to acquire 4 more similar LL sub-images and watermarks are then embedded into three of them. Since one is unchanged, the watermarks can be reversibly extracted and the embedded quantity can be large enough to be visible. Experimental results show that the proposed scheme can embed and extract watermarks and the embedded watermark is apparently with high contrast. The embedded watermark can be extracted under the cropped and the salt & pepper noise attacks. Measuring the largest embedded quantity merits our future study.

## REFERENCES

- 1. Alattar, A.M.: Reversible watermark using the difference expansion of a generalized integer transform. IEEE Trans. on Image Processing 13, 1147–1156 (2004).
