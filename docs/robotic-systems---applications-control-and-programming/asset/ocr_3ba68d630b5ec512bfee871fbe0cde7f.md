Note the highly sparse structure of the matrix \(\mathcal{J}_i\). In fact, if the matrix \(\Pi_i\) is already computed then the computation of the matrix \(\mathcal{J}_i\) does not require any operation. However, if the explicit computation of \(\mathcal{J}\) is needed it can be then computed as \(\mathcal{J} = \mathcal{J}_1 \Pi_1\). Exploiting the sparse structure of matrices \(\mathcal{J}_i\) and \(\Pi_i\), this computation can be performed with a cost of \(29m + 37n\).

# 7. Computation of joint accelerations of the segments

The conventional approach to calculate \(\dot{Q}_i\) is based on time derivation of Eq. (7) as:

```
\(\dot{Q}_i = \mathcal{J}_i^{-1} V_{N+1} + \frac{d}{dt} \mathcal{J}_i^{-1} V_{N+1}\) (42)
```

Eq. (42) represents the second-order inverse kinematic model of the segment \(i\).

In the following, we propose a new and more efficient approach for computation of \(\dot{Q}_i\). From the propagation of acceleration given in Eq. (9), we can derive the following relations:

```
\(V_{N+1} = P_{12}^t V_{12}\) (43)

\(\dot{V}_{12} = H_{12} \dot{Q}_{12} + P_{11}^t V_{11} + \frac{d}{dt} P_{11}^t V_{11}\) (44)

\(V_{11} = H_{11} \dot{Q}_{11}\) (45)
```

Considering the orthogonality properties of the projection matrices \(H_{ij}\) and \(W_{ij}\) given in Eq. (12), by multiplying both sides of Eq. (44) by \(W_{12}^t\) we get:

```
\(W_{12}^t \dot{V}_{12} = \underbrace{W_{12}^t H_{12} \dot{Q}_{12}}_0 + W_{12}^t P_{11}^t V_{11} + \frac{W_{12}^t}{dt} \frac{d}{dt} P_{11}^t H_{11} Q_{11} = W_{12}^t P_{11}^t V_{11}\) (46)
```

Note that the above projection indeed eliminates the term \(\dot{Q}_{12}\) from the equation. From Eqs. (45) and (46), we then obtain:

```
\(\dot{Q}_{11} = (W_{12}^t P_{11}^t H_{11})^{-1} W_{12}^t \dot{V}_{12}\) (47)
```

Where the term defined by \((W_{12}^t P_{11}^t H_{11})^{-1}\) is a scalar.

Again, considering the properties given by Eq. (14), multiplying both sides of Eq. (44) by \(H_{12}^t\) we get:

```
\(\dot{Q}_{12} = H_{12}^t \dot{V}_{12} - H_{12}^t P_{11}^t V_{11} - \underbrace{H_{12}^t \frac{d}{dt} P_{11}^t H_{11}}_0 Q_{11} = H_{12}^t \dot{V}_{12} - H_{12}^t P_{11}^t V_{11}\) (48)
```

Note that, \(H_{12}^t \frac{d}{dt} P_{11}^t H_{11} = 0\) since \(\frac{d}{dt} P_{11}^t\) is along \(H_{11}\) and as can be seen from the description of \(H_{11}\) and \(H_{12}\) in section 3, \(H_{12}^t H_{11} = 0\).

The joint accelerations of the segment \(i\) are then computed in four steps as follows:

+   1. Compute \(\dot{V}_{12}\) from Eq. (43)
+   2. Compute \(\dot{Q}_{11}\) from Eq. (47)
+   3. Compute \(V_{11}\) from Eq. (45)
+   4. Compute \(\dot{Q}_{12}\) from Eq. (48)