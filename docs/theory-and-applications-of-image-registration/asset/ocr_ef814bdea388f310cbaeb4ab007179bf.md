![](bbox=[0.22, 0.07, 0.45, 0.22])

![](bbox=[0.55, 0.07, 0.78, 0.22])

change the detected corners significantly. For this reason, not only are Harris corners insensitive to changes in scene lighting, they are not very sensitive to the orientation and small scale changes.

Using the penny images in Fig. 3.5 and letting $\sigma_1 = \sigma_2 = 1.5$ pixels and $h = 0.05$ when calculating the entries of matrix $\mathbf{N}(x, y)$, 595 points were detected in image (a) and 584 points were detected in image (b). The points representing the 50 locally highest $R$ values in each image are shown in Fig. 3.11. Overall, 15 of the 50 points (shown in yellow) represent the same scene points.

For a color image, matrix $\mathbf{N}$ is replaced with the following [13]:

```
$\mathbf{N}_{c} = \left[\begin{array}{cc} R_{x}^{2}+G_{x}^{2}+B_{x}^{2} & R_{x} R_{y}+G_{x} G_{y}+B_{x} B_{y} \\ R_{x} R_{y}+G_{x} G_{y}+B_{x} B_{y} & R_{y}^{2}+G_{y}^{2}+B_{y}^{2} \end{array}\right],$
```

where $R, G$, and $B$ imply the red, green, and blue bands of a color image and subscripts $x$ and $y$ denote gradients in $x$- and $y$-directions.

When using the color images in Fig. 3.7, 650 points are obtained in image (a) and 652 points are obtained in image (b). The 50 strongest points detected in the images are shown in Fig. 3.12. Of the 50 points, 34 (shown in yellow) represent the same scene points. These points are obtained when letting $\sigma_1 = \sigma_2 = 1.5$ pixels, and $h = 0.05$.

The computational complexity of the Harris corner detector when using windows of size $n \times n$ in an image of size $M \times N$ pixels is on the order of $MNn^2$ multiplications. At each pixel in the image, there is a need to calculate the square matrix $N$, which requires on the order of $n^2$ multiplications.