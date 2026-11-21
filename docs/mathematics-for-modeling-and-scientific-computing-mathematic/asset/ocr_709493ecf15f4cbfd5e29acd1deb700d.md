This function is still \( C^\infty \) and its support is included in the open set \( ]0, L[ \). Then, for \( \ell \in \mathcal{X}' \), we have

```
\(\ell(\psi) = \ell \left( \frac{d}{dx} \varphi + \int_0^L \psi(y) dy \times \frac{d}{dx} \theta \right)\)
\(= \ell \left( \frac{d}{dx} \varphi \right) + \int_0^L \psi(y) dy \times \ell \left( \frac{d}{dx} \theta \right).\)
```

Since \( \ell \in \mathcal{X}' \), we have

```
\(\left| \frac{d\ell}{dx}(\varphi) \right| \le \|\ell\|_\mathcal{X} \|\varphi\|_{H^1}.\)
```

Furthermore, the Cauchy-Schwarz inequality makes it possible to dominate \( \int_0^L |\psi(y) dy| \le \sqrt{L} \|\psi\|_{L^2} \). It follows that

```
\(\|\varphi\|_{H^1} \le \|\psi\|_{L^2} \sqrt{2(1+L^2+L\|\theta\|_{H^1})}.\)
```

We let \( m_1 \) denote the constant, which is dependent on \( L \) \( \theta \), involved in this estimate. Finally, \( \frac{d\ell}{dx} \in C^\infty(]0, L[) \), so that \( \ell(\frac{d}{dx} \theta) \) is well estimate and dominated by \( \|\ell\|_{H^{-1}} \|\frac{d\ell}{dx}\|_{H^1} \le \|\ell\|_\mathcal{X} \|\frac{d\theta}{dx}\|_{H^1} \), we denote the right hand side as \( \|\ell\|_{\mathcal{X}'} m_2 \). We thus obtain

```
\(|\ell(\psi)| = \left| \ell \left( \frac{d}{dx} \varphi \right) + \int_0^L \psi(y) dy \times \ell \left( \frac{d}{dx} \theta \right) \right| \le \|\psi\|_{L^2} \|\ell\|_{\mathcal{X}'} (m_1 + \sqrt{L}m_2).\)
```

Then, \( \ell \) is extended as a continuous linear form on \( L^2(]0, L[) \), and by the Riesz theorem (theorem 4.37 in [GOU 11]), we can identify it to a function \( p \in L^2(]0, L[) \) :

```
\(\ell(\psi) = \int_0^L p(x) \psi(x) dx.\)
```

**NOTE 2.10.** – Lemma 2.12 can be adapted to higher dimensions where it is known as “Necas’s lemma” (NEC 96). In the whole space (respectively in a periodic domain), it can be proved directly by using the Fourier transform (respectively Fourier series). Recall that \( \widehat{\nabla \varphi}(\xi) = i\xi \hat{\varphi}(\xi) \) and therefore

```
\(\|\phi\|_{H^1}^2 = \frac{1}{(2\pi)^N} \int (1+\xi^2)|\hat{\phi}(\xi)|^2 d\xi.\)
```

This allows us to define the dual norm

```
\(\|\ell\|_{H^{-1}} = \frac{1}{(2\pi)^N} \int \frac{|\hat{\ell}(\xi)|^2}{1+\xi^2} d\xi.\)
```