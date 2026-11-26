Exploiting the sparse structure of matrices \(H_{11}\), \(H_{12}\), and \(W_{12}\) as well as an appropriate scheme for projection of the equations, the cost of computing \(\dot{\boldsymbol{Q}}_i = \begin{bmatrix} \dot{\boldsymbol{Q}}_{i2} \\ \dot{\boldsymbol{Q}}_{i1} \end{bmatrix}\) for each segment is of \((10m + 10n)\).

# 8. Inverse dynamic model

The inverse dynamic computation for the parallel robot consists of determination of the required active joints torques to achieve a desired acceleration of the mobile platform, which is needed for accurate control of the robot. In this section, we review the approach proposed by Khalil et al in (Khalil & Guegan, 2004) (Khalil & Ibrahim, 2007). Our contribution is to show that by using the factorized expression of the Jacobian matrix, and the new formulation of acceleration joints, a significantly better computational efficiency can be achieved for the inverse dynamic calculation.

# 8.1 Computation of inverse dynamic model

The dynamical equation of motion for each segment is given by:

```
\(\mathcal{M}_i \dot{\boldsymbol{Q}}_i + \boldsymbol{C}_i + \boldsymbol{G}_i + \mathcal{J}_{\mathcal{B}_i}^T \boldsymbol{F}_2 = \boldsymbol{\Gamma}_i\) (49)
```

Where:

+   - \(\boldsymbol{F}_{2i}\) is the force exerted to the mobile platform by the segment \(i\) (Fig. 5).
+   - \(\mathcal{J}_{\mathcal{B}_i}\) is the Jacobian matrix of the segment \(i\), computed to the point \(\mathcal{B}_i\). The expression of \(\mathcal{J}_{\mathcal{B}_i}\) is given by:

```
\(\mathcal{J}_{\mathcal{B}_i} = \hat{\boldsymbol{P}}_{i2}^{-1} \mathcal{J}_i\) (50)
```

+   - \(\boldsymbol{C}_i + \boldsymbol{G}_i\) represents the contribution of the Coriolis, centrifugal, and gravitional terms.
+   - \(\boldsymbol{\Gamma}_i\) represents the joint force vector of the segment \(i\).

The contact forces exerted to the mobile platform by the segments, shown in Fig. 5, are computed from Eq. (49) as:

```
\(\boldsymbol{F}_{i2} = -\mathcal{J}_{\mathcal{B}_i}^{-T} (\mathcal{M}_i \dot{\boldsymbol{Q}}_i + \boldsymbol{C}_i + \boldsymbol{G}_i) + \mathcal{J}_{\mathcal{B}_i}^{-T} \boldsymbol{\Gamma}_i\) (51)
```

The dynamic behavior of the mobile platform is given by the following relation:

```
\(\boldsymbol{F}_{N+1} = \Lambda_C \dot{\boldsymbol{V}}_{N+1} + (\boldsymbol{G}_C + \boldsymbol{C}_C)\) (52)
```

Where:

+   - \(\boldsymbol{F}_{N+1}\) is the spatial force applied at the point C, representing the contribution of the contact forces \(\boldsymbol{F}_{iN}\) propagated to the point C:

```
\(\boldsymbol{F}_{N+1} = \begin{bmatrix} \boldsymbol{n}_{N+1} \\ \boldsymbol{f}_{N+1} \end{bmatrix} = \sum_{i=1}^6 \boldsymbol{P}_{i2}^T \boldsymbol{F}_{i2}\) (53)
```

+   - \(\Lambda_C \in \Re^{6 \times 6}\) is the spatial inertia matrix of the mobile platform:

```
\(\Lambda_C = \begin{bmatrix} \boldsymbol{I}_C & -m_C \boldsymbol{G}\tilde{C} \\ -m_C \tilde{\boldsymbol{G}}C & m_C \boldsymbol{U} \end{bmatrix}\) (54)
```