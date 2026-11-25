so

$$\int \{\partial_2 C(x, \xi, \tau)\}^* d\xi$$ (4.110)

satisfies the Black/Scholes PDE, and the right hand side of (4.109) gives the equivalent representation of the payoff. So the value of (4.110) for any time to maturity \(\tau = T_2 - T_1\) can be statically replicated by \(\xi(\alpha + 1)^{-1}\) units of the cash-or-nothing binary image \(\mathbb{I}\{x > \xi\}\) and \(-(\alpha + 1)^{-1}\) units of the asset-or-nothing binary \(\mathbb{I}\{\xi > x\}\). Using the Buchen/Konstandatos notation (given in equations (4.59) and (4.60)), the value of (4.110) can be written as

$$\frac{\sigma^2}{2\tau} \left( \xi B_{\xi}^{+^*}(x, \tau) - A_{\xi}^{-}(x, \tau) \right)$$

Substituting this into (4.108), one obtains

$$C(x, y, \tau) \mathbb{I}\{x > y\} + \left( C(x, y, \tau) + \frac{\sigma^2}{2\tau} \left( y B_y^{+^*}(x, \tau) - A_y^{-}(x, \tau) - x B_x^{+^*}(x, \tau) + A_x^{-}(x, \tau) \right) \right) \mathbb{I}\{x < y\}$$ (4.111)

As per Section 4.3.2, the standard call option prices \(C\) can likewise be expressed in terms of cash-or-nothing and asset-or-nothing binaries, e.g.

$$C(x, y, \tau) = A_y^+(x, \tau) - y B_y^+(x, \tau)$$

Furthermore, note that at the money, i.e. when the strike equals the current value of the underlying asset, the binary building blocks simplify to

$$A_2^+(x, \tau) = x \mathcal{N}(s \bar{h}_1 \sqrt{\tau})$$ $$B_2^+(x, \tau) = e^{-r\tau} \mathcal{N}(s \bar{h}_2 \sqrt{\tau})$$

with

$$\bar{h}_{1,2} = \frac{r \pm \frac{1}{2} \sigma^2}{\sigma}$$

so (4.111) becomes

$$(A_y^+(x, \tau) - y B_y^+(x, \tau)) \mathbb{I}\{x > y\} + \eta(\tau) x \mathbb{I}\{x < y\} + \frac{\sigma^2}{2\tau} \left( y B_y^{+^*}(x, \tau) - A_y^{-}(x, \tau) \right) \mathbb{I}\{x < y\}$$ (4.112)

with

$$\eta(\tau) = \mathcal{N}(\bar{h}_1 \sqrt{\tau}) - e^{-r\tau} \mathcal{N}(\bar{h}_2 \sqrt{\tau}) + \frac{\sigma^2}{2\tau} \left( \mathcal{N}(-\bar{h}_1 \sqrt{\tau}) - e^{-r\tau} \mathcal{N}(\bar{h}_2 \sqrt{\tau}) \right)$$

For time \(T_1\) payoffs of the type

$$A_{\xi_2}^{+^*}(X(T_1), \tau) \mathbb{I}\{s_1 X(T_1) > s_1 \xi_1\}$$ (4.113)

Buchen and Konstandatos (2005) introduce the notation \(A_{\xi_1, \xi_2}^{+^*, s_2}\) and call this