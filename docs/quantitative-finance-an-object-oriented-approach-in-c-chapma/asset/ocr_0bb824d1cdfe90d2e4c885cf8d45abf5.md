Furthermore, define the $(m-1)$-vectors $\hat{\mu}^{(j)}$ and $\hat{z}^{(j)}$ by

$$\hat{z}_k^{(j)} = z_k$$ $$\hat{\mu}_k^{(j)} = -\frac{1}{2} h_j \bar{C}_{jk}^+ \quad \text{for } k \neq j$$

Then (4.122) can be written as

$$\eta \exp \left\{ -\frac{1}{2} (\hat{z}^{(j)})^\top (\bar{C}^{(j)})^+ \hat{z}^{(j)} + (\hat{\mu}^{(j)})^\top \hat{z}^{(j)} - \frac{1}{2} h_j^2 \bar{C}_{jj}^+ \right\} =$$ $$\eta \exp \left\{ -\frac{1}{2} (\hat{z}^{(j)} - \bar{C}^{(j)} \hat{\mu}^{(j)})^\top (\bar{C}^{(j)})^+ (\hat{z}^{(j)} - \bar{C}^{(j)} \hat{\mu}^{(j)}) \right\} \cdot \exp \left\{ \frac{1}{2} \left( (\hat{\mu}^{(j)})^\top \bar{C}^{(j)} \hat{\mu}^{(j)} - h_j^2 \bar{C}_{jj}^+ \right) \right\}$$ (4.125)

If $\bar{p}_j$ is the rank of $\bar{C}^{(j)}$ and the $(m-1)$-vector $\bar{h}^{(j)}$ is defined by

$$\bar{h}^{(j)} = h^{(-j)} - \bar{C}^{(j)} \hat{\mu}^{(j)}$$ (4.126)

where $h^{(-j)}$ is the vector $h$ with the $j$-th element removed, then we arrive at the representation (4.121), with

$$\hat{\kappa}_j = \sqrt{\frac{\det_{p_j} \bar{C}^{(j)}}{(2\pi)^{p_j - \bar{p}_j} \det_{p_j} C}} \exp \left\{ \frac{1}{2} \left( (\hat{\mu}^{(j)})^\top \bar{C}^{(j)} \hat{\mu}^{(j)} - h_j^2 \bar{C}_{jj}^+ \right) \right\}$$

Similarly, for option gamma we have

$$\frac{\partial^2 V_t}{\partial X_t^2(t)} = P_t \frac{\partial^2 I_t}{\partial X_t^2(t)} + 2 \frac{\partial P_t}{\partial X_t(t)} \frac{\partial I_t}{\partial X_t(t)} + I_t \frac{\partial^2 P_t}{\partial X_t^2(t)}$$ (4.127)

where

$$\frac{\partial^2 P_t}{\partial X_t^2(t)} = \bar{\alpha}_i(X_i(t))^{-2} \left( X_i(t) \frac{\partial P_t}{\partial X_i(t)} - P_t \right) = \bar{\alpha}_i(\bar{\alpha}_i - 1) \frac{P_t}{(X_i(t))^2}$$ (4.128)

and

$$\frac{\partial^2 I_t}{\partial X_t^2(t)} = \sum_{j=1}^m \frac{\partial^2 h_j}{\partial X_t^2(t)} \hat{\kappa}_j$$ $$\cdot \underbrace{\int_{-\infty}^{\hat{h}_1^{(j)}} \cdots \int_{-\infty}^{\hat{h}_{m-1}^{(j)}} (2\pi)^{-\bar{p}_j (\det_{p_j} \bar{C}^{(j)})^{-1} \star \exp \left\{ -\frac{1}{2} (\hat{z}^{(j)})^\top (\bar{C}^{(j)})^+ \hat{z}^{(j)} \right\} d\hat{z}^{(j)}}_{I_j^{(j)}}$$ $$+ \sum_{j=1}^m \frac{\partial h_j}{\partial X_t(t)} \left( \frac{\partial \hat{\kappa}_j}{\partial X_t(t)} \hat{I}_j^{(j)} + \hat{\kappa}_j \frac{\partial \hat{I}_j^{(j)}}{\partial X_t(t)} \right)$$ (4.129)

The derivative of the multivariate normal integral $\hat{I}_j^{(j)}$ with respect to $X_l(t)$ can be calculated using dIDX() on the appropriate MultivariateNormal object.