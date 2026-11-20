We added as a mathematical hypothesis the condition that \(\psi(z, \cdot)\) is an analytical function coming from a Fourier transform of a function with compact support (a sort of “frequency” bounded limited signal - [2])

```
\(\psi(z, \vec{r}) = \mathcal{F}_{\omega \to z}^{-1}[\tilde{\psi}(\omega, \vec{r})] = \frac{1}{\sqrt{2\pi}} \int_{-\Lambda}^{\Lambda} e^{-i\omega z} \tilde{\psi}(\omega, \vec{r}) d\omega. \quad (10.25)\)
```

Here \(\Lambda\) is such that \(\text{supp } \tilde{\psi}(\omega, \cdot) \subset [-\Lambda, \Lambda]\).

The operational solution of Equation (10.24) is thus given by the mathematically well-defined expression (note now the functional equality on the Hilbert Space \(L^2(R^2)\) sense)

```
\(\tilde{\psi}(\omega, \vec{r}, \vec{r}') \stackrel{L^2(R^2)}{=} i^+ + i e^{+i\omega z'} \left\{ \vec{r} \left| \left[ \left( \frac{1}{2} \Delta - (V - \omega) \right)^{-1} \right] \right| \vec{r}' \right\}\)
\(L^2 \equiv + i e^{i\omega z'} \left\{ \int_0^\infty d\zeta \left\langle \vec{r} \left| \left( \exp \zeta \left( \frac{1}{2} \Delta - (V - \omega) \right) \right) \right| \vec{r}' \right\rangle \right\}\)
```

```
\(L^2(R^2) \stackrel{=}{+} i e^{i\omega z'} \left\{ \int_0^\infty d\zeta e^{-\zeta \zeta} \left[ \int_{\vec{r}(0)=\vec{r}^\prime}^{\vec{r}(\zeta)=\vec{r}} D\vec{r}[\sigma(\alpha)] \right. \right.\)
\(\left. \times \exp \left( -\frac{1}{2} \int_0^\zeta \left( \frac{d\vec{r}}{d\sigma}(\sigma) \right)^2 d\sigma \right) \right.\)
\(\left. \times \exp \left( -\int_0^\zeta V(\vec{r}(\sigma)) d\sigma \right) \right] \right\} \quad (10.26)\)
```

In the depth dependent notation, we re-write Equation (10.26) in the more invariant form

```
\(\psi[(z, \vec{r}), (z', \vec{r}')]\)
\(= i \frac{1}{\sqrt{2\pi}} \left\{ \int_{-\Lambda}^{\Lambda} d\omega e^{-i\omega(z-z')} \left[ \int_0^\infty d\zeta e^{+i\omega\zeta} \right. \right.\)
\(\left. \times \left( \int_{\vec{r}(0)=\vec{r}^\prime}^{\vec{r}(\zeta)=\vec{r}} D\vec{r}[\sigma(\alpha)] \exp \left( -\frac{1}{2} \int_0^\zeta \left( \frac{d\vec{r}}{d\sigma} \right)^2 (\sigma) d\sigma \right) \right. \right.\)
\(\left. \left. \times \exp \left( -\int_0^\zeta V[\vec{r}(\sigma)] d\sigma \right) \right] \right] \right\}. \quad (10.27)\)
```