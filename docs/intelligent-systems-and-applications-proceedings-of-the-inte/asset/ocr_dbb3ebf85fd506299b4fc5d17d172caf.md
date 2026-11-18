the bit "0" is retrieved, and if the difference value d_i = -1 is met, the bit "-1" is retrieved.

**Step4:** The whole difference value d_s of the transformed image is scanned again. If the difference value d_i > 1, the difference value will be subtracted by 1 and if the difference value d_i < -1, the difference value will be added by 1.

**Step5:** Apply the inverse integer transform to each block of the transformed image to obtain the original image.

# ## 3. Experimental Results

The performance of our proposed reversible data hiding method has been evaluated by a number of experiments on 512×512 grayscale images. Figure 1 shows the original Lena image, histogram of the original image and histogram of the difference values. As expected, it is seen that the histogram of the difference value is distributed close to zero. We use random number as the hidden data for experimental simulations. The performance of the marked image is quantitatively measured by peak signal-to-noise ratio (PSNR) defined by

```
MSE = \frac{1}{mn} \sum_{i=0}^{m-1} \sum_{j=0}^{n-1} (s_y - y_g)^2
```

```
PSNR = 10 \times \log_{10} (\frac{255^2}{MSE})
```

where s_y is the grayscale value of the (i, j) pixel of original image s; y_g is the grayscale value of the (i, j) pixel of the marked image y; MSE is the mean square error; m is the height of the image; n is the width of the image; and 255 is the maximum grayscale value for 8-bit image.

The data embedding capacity (pure payload) is the number of embedded bits minus the amount of data used to represent the overhead information. In Table 2, we compare the pure payload for different block sizes under the same PSNR, and we find that the largest data embedding capacity is achieved for 3×3 block size. The comparison of the Ni et al. method [11], the HKC et al. method [6] and the proposed method using 3×3 block size is shown in Table 3 including maximum pure payload and PSNR. It is seen that the proposed method can achieve the highest PSNR and a quite large data embedding capacity. Table 4 also shows the comparison of the pure payload under the same PSNR for the Ni et al. method, the HKC et al. method and the proposed method. It is obvious that our method is able to obtain a largest data embedding capacity of the same PSNR. By experimental simulations, some marked images of the proposed method using the 3×3 block size are shown in Figure 2(a)-(f). It is found that the marked images are almost the same as the original images after data embedding.