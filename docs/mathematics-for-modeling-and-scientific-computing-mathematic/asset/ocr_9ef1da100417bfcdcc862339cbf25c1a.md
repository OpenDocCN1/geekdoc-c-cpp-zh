Now \(\lambda(1-\lambda) \le 1/2\) so \(2 - \frac{4}{\sqrt{\lambda(1-\lambda)}} \le 0\) and we thus arrive at

```
\(\left\| \Delta t \sum_{k=0}^{n-1} (I + \Delta t A_h)^{n-1-k} A_h r^k \right\| \le \lambda \sup_{k \in \{0, \dots, n-1\}} \|r^k\| \frac{8\sqrt{n}}{\sqrt{\lambda(1-\lambda)}}.\)
```

We now recall that

```
\(r_j^n = \int_{t^n}^{t^{n+1}} \int_{t^n}^s \frac{d}{d\sigma} \tilde{u}(\sigma) d\sigma ds = \int_{t^n}^{t^{n+1}} \int_{t^n}^s [A_h \tilde{u}]_j(\sigma) d\sigma ds\)
```

so

```
\(\|r^n\| \le \int_{t^n}^{t^{n+1}} \int_{t^n}^{t^{n+1}} \|A_h\| \|\tilde{u}(\sigma)\| d\sigma ds = \int_{t^n}^{t^{n+1}} \int_{t^n}^{t^{n+1}} \|A_h\| \|e^{\sigma A_h} \tilde{u}(0)\| d\sigma ds\)
\(\le \Delta t^2 \|A_h\| \sup_{\sigma \ge 0} \|e^{\sigma A_h}\| \|\tilde{u}(0)\|\)
```

Now we can set the inequality

```
\(\|A_h\| \le \frac{c}{kh} \left( \|I + \frac{kh}{c} A_h\| + \|I\| \right) \le \frac{2c}{kh}.\)
```

and we recall that \(\|e^{\sigma A_h}\| \le 1\). We thus arrive at

```
\(\|r^n\| \le \frac{2c \Delta t^2}{kh} \|\tilde{u}(0)\| = 2\lambda \Delta t \|\tilde{u}(0)\|.\)
```

We deduce from this that

```
\(\left\| \Delta t \sum_{k=0}^{n-1} (I + \Delta t A_h)^{n-1-k} A_h r^k \right\| \le \frac{16 \lambda^2 \Delta t \sqrt{n}}{\sqrt{\lambda(1-\lambda)}} \|\tilde{u}(0)\|\)
\(= \frac{16 \lambda^2}{\sqrt{1-\lambda}} \sqrt{\frac{n \Delta t}{c}} \sqrt{kh} \|\tilde{u}(0)\|.\)
```

Thus, we can find a constant \(C > 0\), which depends on the velocity \(c\) and on \(\lambda \in ]0, 1[\), such that

```
\(\|u^n - \tilde{u}(t^n)\| \le \underbrace{\|u^0 - \tilde{u}(0)\|}_{=0} + C \sqrt{Th}.\)
```