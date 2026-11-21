# NOTE 3.9: Necessary and Sufficient Condition of Integrability

With respect to a first-order differential with any number of variables (3.278a, b), the necessary condition of immediate integrability (3.278c) (existence of an integrating factor (3.282)) have already been proven. Next are proven (note(3.9 3.10-3.11)) the sufficient condition for immediate integrability (existence of an integrating factor). The latter proof is based on the reduction of the number of variables of a differential of first order (note 3.10), which may also be used as a method of integration (note 3.11). Next will be proven that the conditions of integrability that were shown to be necessary are also sufficient and apply to differentials of first order with any number of variables; the conditions of immediate integrability (3.278c) [integrability (3.282)] requiring the vanishing of the curl bivector (helicity trivector) are both necessary and sufficient for the differential first-order differential in N variables to be an exact differential (3.276b) ≡ (3.307a) [to have an integrating factor \(\lambda\) in (3.281b)], so that upon multiplication by it the form becomes an exact differential (3.284b) ≡ (3.307b):

\(\sum_{n=1}^N X_n \, dx_n = \sum_{n=1}^N \frac{\partial \Phi}{\partial x_n} dx_n = d\Phi, \lambda^{-1} d\Phi.\) (3.307a, b)

With respect to immediate integrability (3.278c; 3.307a), the necessary condition is proved by the sequence (3.276a–d; 3.277a–c); for the sufficient condition, the starting point is the Stokes theorem (III.3.99a–d) for a surface (3.308a):

\(\int_{D_2} \sum_{n,m=1}^N (\partial X_n / \partial x_m - \partial X_m / \partial x_n) \, dS_{nm} = \int_{D_1} \sum_{n=1}^N X_n \, dx_n,\) (3.308a)

where \(D_2\) is (Figure 3.10) a regular surface with the area element specified by the bivector \(dS_{nm}\) supported on the closed regular curve that is its boundary \(D_1 \equiv \partial D_2\) along which the displacement is \(dx_n\). Substituting (3.278c) in (3.308a), it follows that the first-order differential, integrated along any closed regular loop, is zero (3.308b):

\(0 = \int_{D_1} \sum_{n=1}^N X_n \, dx_n, \quad d\Phi = \sum_{n=1}^N X_n \, dx_n,\) (3.308b, c)

and hence it must be the differential of a function (3.308c).