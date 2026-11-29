follows:

```
\(\phi_1 = (\mu_{20} + \mu_{02}),\) (3.11)

\(\phi_2 = (\mu_{20} - \mu_{02})^2 + 4\mu_{11}^2,\) (3.12)

\(\phi_3 = (\mu_{30} - 3\mu_{12})^2 + (3\mu_{21} - \mu_{03})^2,\) (3.13)

\(\phi_4 = (\mu_{30} + \mu_{12})^2 + (\mu_{21} + \mu_{03})^2,\) (3.14)

\(\phi_5 = (\mu_{30} - 3\mu_{12})(\mu_{30} + \mu_{12})[(\mu_{30} + \mu_{12})^2 - 3(\mu_{21} + \mu_{03})^2]\)
\(+ (3\mu_{21} - \mu_{03})(\mu_{21} + \mu_{03})\)
\([3(\mu_{30} + \mu_{12})^2 - (\mu_{21} + \mu_{03})^2],\) (3.15)

\(\phi_6 = (\mu_{20} - \mu_{02})[(\mu_{30} + \mu_{12})^2 - (\mu_{21} + \mu_{03})^2]\)
\(+ 4\mu_{11}(\mu_{30} + \mu_{12})(\mu_{21} + \mu_{03}).\) (3.16)

\(\phi_7 = (3\mu_{21} - \mu_{03})(\mu_{30} + \mu_{12})[(\mu_{30} + \mu_{12})^2 - 3(\mu_{21} + \mu_{03})^2]\)
\(- (\mu_{30} - 3\mu_{12})(\mu_{21} + \mu_{03})\)
\([3(\mu_{30} + \mu_{12})^2 - (\mu_{21} + \mu_{03})^2].\) (3.17)
```

The window is required to be circular because square and rectangular windows cannot contain the same image pattern when they are rotated with respect to each other by angles that are not a multiple of 90°.

Using intensity gradients at pixels within a window of size \(n \times n\), the central moment of order \(pq\) of the window was described by Eq. (3.3), and using color gradients at the pixels, it was described by Eq. (3.4) for a color image.

Use of intensity gradients instead of intensities and color gradients instead of colors makes point detection less dependent on raw intensities and colors and helps to detect more homogenous points in images with global radiometric differences. Since gradients enhance noise, to make the process less sensitive to noise, an image should be smoothed before calculating its gradients.

By maximizing \(\phi_2\) using images (a) and (b) in Fig. 3.5 after the images are smoothed with a Gaussian filter of standard deviation 1 pixel and using windows of size \(15 \times 15\) pixels, 386 points are obtained in image (a) and 384 points are obtained in image (b). The points representing the highest 50 \(\phi_2\)s are shown in Fig. 3.8 in red or yellow. Points in yellow represent the same scene points and, thus, are homogenous points. There are 19 homogenous points in the images.

Instead of \(\phi_2\), other invariant moments can be used to detect different sets of points. Different invariant moments capture different local geometric properties of an image, thus, produce different gardens.

To show results on color images, the garden images (a) and (b) in Fig. 3.7 were used after smoothing with a Gaussian filter of standard deviation 1 pixel. Overall, 336 points are obtained in image (a) and 316 points in image (b) when using