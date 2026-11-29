![](bbox=[0.15, 0.11, 0.48, 0.35])

![](bbox=[0.52, 0.11, 0.85, 0.35])

(a)

(b)

![](bbox=[0.15, 0.4, 0.48, 0.6])

![](bbox=[0.52, 0.4, 0.85, 0.6])

(c)

(d)

**Figure 6.1** (a) and (b) Aerial images of the Dayton International Airport. These images are courtesy of Google Maps and Microsoft Bing, respectively. (c) Registration of the images by Algorithms 6.1.a and 6.1.b. (d) The translation histogram created by Algorithm 6.1.b while matching random line pairs in the images.

test image is shown in blue. The registration is not very accurate due to the discrete nature of the estimated rigid parameters, but it is accurate enough to produce the homologous lines shown in Fig. 6.2c and d when letting $\varepsilon_\theta = 5^\circ$, $\varepsilon_s = 5$ pixels, and $\varepsilon_\ell = 50$ pixels. Homologous lines are shown with the same color. By reducing the number of parallel lines, the likelihood of false peaks forming in the histograms is reduced.

The weakness of clustering is that parameters resulting from most line matches are selected without verification of the correctness of the obtained parameters. Due to the random nature of the line selection process, a correct set of parameters may be obtained when running the program once, but when running the program again on the same images, the correct parameters may