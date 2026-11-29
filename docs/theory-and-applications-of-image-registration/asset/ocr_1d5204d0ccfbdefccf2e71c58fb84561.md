testing various combinations of four homologous line pairs, whenever the combination producing more homologous lines than before is found, the initial set of homologous lines is replaced with the newly found homologous lines and the initial homography parameters are replaced with the newly found homography parameters. This process is repeated until the number of homologous lines can no longer be increased within a required number of iterations.

If $n_{i}$ is the number of initial homologous lines, and assuming half of the initial correspondences are incorrect, if four homologous line pairs are selected from the set of initial homologous lines, the probability that they all correctly correspond to each other is $\frac{1}{16}$. Therefore, on average, every 16 iterations produces four homologous line pairs that truly correspond. Depending on the accuracy of detected lines, some homologous line pairs produce more homologous lines than others. The iterative process, in effect, identifies accurately positioned and oriented lines in the images and uses them to determine the homography parameters.

Since there is a limited number of homologous lines in the images, if the process is found not to increase the number of homologous lines after some iterations, the process is stopped and the homography transformation finding the most homologous lines is used to register the images. In the following experiments, the process is stopped wherever the number of homologous lines is not increased after $N$ iterations, where $N$ is the smaller of $n_{i}^{2}$ and 10,000.

The maximum 10,000 iterations is a compromise between speed and accuracy. As the number of iterations increases, it is possible to find more homologous lines but at an increasingly higher computational cost. The 10,000 iterations can be replaced by an error tolerance. For example, the process can be stopped whenever registration error falls below a required tolerance, such as 1 pixel. The number of iterations and the required error tolerance can both be used to stop the process if the required error tolerance is not reached after an afforded number of iterations.

Registration error is calculated using the root-mean-squared error (RMSE) measure. If $n_{t}$ homologous lines are obtained in the images, RMSE is calculated using the following formula:

```
\begin{equation}
RMSE = \left\{ \frac{1}{n_t} \sum_{i=1}^{n_t} \frac{d_1^2 + d_2^2}{2} \right\}^{\frac{1}{2}}, \quad (11.7)
\end{equation}
```

where $d_1$ and $d_2$ are orthogonal distances of the endpoints of line $i$ in the reference image after the line is transformed with the obtained homography to the line corresponding to it in the test image.

Two lines are considered homologous under the obtained homography if (1) the mean of the orthogonal distances of the endpoints of the line in the reference image, after the line is transformed by the obtained homography, to the line in the test image is within a required distance tolerance $\epsilon_d$ pixels, and (2)