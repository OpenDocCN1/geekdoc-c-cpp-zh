be missed. Steps to determine the number of homologous lines obtained from the estimated parameters are required in Algorithms 6.1a and 6.1b, and if sufficient homologous lines are not obtained, the process needs to be repeated to reestimate the parameters. This verification step should be repeated until the estimated parameters produce a sufficiently high number of homologous lines in the images.

Rather than adding a verification step to the clustering-based correspondence algorithm, we can use a RANSAC-based algorithm [1], which already has a built-in verification step, to find homologous lines in images.

# ## 6.4 Finding Homologous Lines by RANSAC

In a RANSAC paradigm, a hypothesis is formed from minimal information in images and the correctness of the hypothesis is verified using additional information in the images. To find correspondence between lines in two images under a required transformation model, a sufficient number of lines are selected from each image and transformation parameters are estimated from them. The correctness of the estimated (hypothesized) parameters is then verified using other lines in the images.

Without knowledge about homologous lines in the images, RANSAC may require a very large number of iterations before arriving at a hypothesis that is supported by other lines in the images. Therefore, if no knowledge about homologous lines in the images is available, RANSAC is practical only when the transformation model has a very small number of parameters.

In this section, determination of rigid transformation parameters from line parameters by RANSAC is described. Given directed lines {L'i: i = 1, ..., m} in the reference image and directed lines {L'j: j = 1, ..., n} in the test image, we would like to find parameters θ, tx, and ty of a rigid transformation to register the images and also to find homologous lines in the images.

| **Algorithm 6.2 Finding rigid transformation parameters by RANSAC** |
| Parameter h₁ is the minimum number of homologous lines that should satisfy a hypothesized transformation model to consider the transformation correct. Parameter t shows the number of hypotheses generated so far, and tₘ is the maximum number of consecutive hypotheses not supported by at least h₁ homologous lines before declaring failure. |
| 1. Let t = 0. |
| 2. Select lines L'₁ and L'₂ randomly from the reference image. Also, select lines L'₁ and L'₂ randomly from the test image and assume L'₁ corresponds to L'₁ and L'₂ corresponds to L'₂. Also, increment t by 1. |