uncertainties or variances, least-squares error is reached when the square residuals are normalized by the reciprocals of the residual variances [71]. If $σ_i^2$ is the variance of the ith observation, by letting $w_i = 1/σ_i$, we can normalize the residuals by replacing $x_i$ with $w_i x_i$ and $f_i$ with $w_i f_i$. Therefore, letting $A'_{ij} = A_{ij} w_i$ and $b'_i = b_i w_i$, Eq. (5.114) converts to

$A'^T A' X = A'^T b'$ (5.118)

producing the least-squares solution

$X = (A'^T A')^{-1} A'^T b'$ (5.119)

If variances at the sample points are not known, $w_i$ is set inversely proportional to the magnitude of residual at the ith observation. That is, if

$r_i = F_i - x_i \hat{a}, i = 1, ..., n$ (5.120)

then

$w_i = 1/(|r_i| + ε), i = 1, ..., n$ (5.121)

$ε$ is a small number, such as 0.01, to avoid division by zero.

Since the weights depend on estimated errors at the points, better weights can be obtained by improving the estimated parameters. If (5.120) represents residuals calculated using the model obtained by OLS and if denoting the initial model by $f_0(x)$, the residuals at the $(k+1)$st iteration can be estimated from the model obtained at the kth iteration:

$r_i^{(k+1)} = F_i - f_k(x_i); i = 1, ..., n$ (5.122)

The process of calculating the weights and the process of improving the model parameters are interconnected. From the residuals, weights at the points are calculated, and using the weights, the model parameters are estimated. The residuals are recalculated using the refined model and the process is repeated until the sum of square weighted residuals calculated in an iteration is not noticeably lower than that obtained in the preceding iteration.

If some information about the uncertainties of homologous points is available, the initial weights can be calculated using that information. This enables the initial model parameters to be estimated by WLS rather than by OLS, achieving a more accurate initial model. For instance, if a point in each image has an associating feature vector, the distance between the feature vectors of the ith homologous points can be used as $|r_i|$ in (5.121). The smaller the distance between the feature vectors of homologous points, the more likely it will be that the correspondence is correct and, thus, the smaller will be the correspondence uncertainty.

The main objective in WLS estimation is to provide a means to reduce the influence of outliers on the estimation process. Although weighted mean can