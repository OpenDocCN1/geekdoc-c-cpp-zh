![](bbox=[0.32, 0.08, 0.7, 0.27])

Fig. 4. Expansion Region between Lnew and Hnew

The region possessing diagnostic importance for the physician locates between H and L in the histogram, therefore, we defined the gray level gradient between H and L as the region for contrast enhancement. regions fall outside of H and L are diagnostically insignificant and can be compressed. Expanding the two compressible area to each end of the histogram is shown in Figure 5. Adding the unused gray level gradient outside of Le and He is generated a space for gray level gradient between Hnew and Lnew, which can be used for properly stretching the area between H and L for image enhancement. The histogram after ALRHS is shown in Figure 3(b).

```
NewPixel(k) = \left\{ \begin{array}{ll} \left[ \frac{Pixel(K)-Le}{z} \right] & , for Pixel(K) \le L (1) \\ \left[ \frac{Pixel(K)-L}{H-L} \right] \frac{Hnew-Lnew}{H-L} + Lnew & , for L < Pixel(K) < H (2) \\ 255 - \left[ \frac{He-Pixel(K)}{z} \right] & , for H \le Pixel(K) (3) \end{array} \right.

H_{new} = 255 - \left[ \frac{He - H + 1}{z} \right] + 1 (4)

L_{new} = \left[ \frac{L - Le + 1}{z} \right] - 1 (5)
```

In this research, we validated ALRHS by using MATLAB[1] and Simulink[3]. The image samples used for validation come from MRI. Coherence Tomography and X-Ray images of human abdominal, chest and neck. An experienced physician has determined the proper value of H, L and Z to exploit the ALRHS algorism. Original determined images after ALRHS and CLAHE enhancement are demonstrated and analyzed as below (Fig. 5-7). In Figure 5, the edge of liver tumor became more clear after ALRHS enhancement (Pointed by an arrow in Fig. 5 b) comparing to the original image (Fig. 5 a). Furthermore, the image after ALRHS enhancement shows relative less over-enhancement when in contrast to CLAHE enhancement (Over-enhancement is indicated by the arrow in Fig. 5 c).