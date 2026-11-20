
```
**Algorithm 12** Sketch for $\ell_2$ based on normal distribution

**Initialize:**
1: Choose $Y_1, ..., Y_n$ independently, each from $\mathcal{N}(0, 1)$
2: $z \leftarrow 0$

**Process (token $(j, c)$):**
3: $z \leftarrow z + c Y_j$

**Output:** $z^2$
```

Let $Z$ denote the value of z when this algorithm finishes processing $\sigma$. Then $Z = \sum_{j=1}^n f_j Y_j$. From basic statistics, using the independence of the collection $\{Y_j\}_{j \in [n]}$, we know that $Z$ has the same distribution as $\|f\|_2 Y$, where $Y \sim \mathcal{N}(0, 1)$. This is a fundamental property of the normal distribution.$^1$ Therefore, we have $\text{E}Z^2 = \|f\|_2^2 = F_2$, which gives us our unbiased estimator for $F_2$.

## 8.2 Stable Distributions

The fundamental property of the normal distribution that was used above has a generalization, which is the key to generalizing this algorithm. The next definition captures the general property.

**Definition 8.2.1.** Let $p > 0$ be a real number. A probability distribution $\mathcal{D}_p$ over the reals is said to be _p-stable_ if for all integers $n \ge 1$ and all $c = (c_1, ..., c_n) \in \mathbb{R}^n$, the following property holds. If $X_1, ..., X_n$ are independent and each $X_i \sim \mathcal{D}_p$, then $c_1 X_1 + \cdots + c_n X_n$ has the same distribution as $c X$, where $X \sim \mathcal{D}_p$ and

```
$\tilde{c} = (c_1^p + \cdots + c_n^p)^{1/p} = \|c\|_p$ .
```

The concept of stable distributions dates back to Lévy [Lév54] and is more general than what we need here. It is known that $p$-stable distributions exists for all $p \in (0, 2]$, and do not exist for any $p > 2$. The fundamental property above can be stated simply as: “The standard normal distribution is 2-stable.”

Another important example of a stable distribution is the Cauchy distribution, which can be shown to be 1-stable. Just as the standard normal distribution has density function

```
$\phi(x) = \frac{1}{\sqrt{2\pi}} e^{-x^2/2}$ ,
```

the Cauchy distribution also has a density function expressible in closed form as

```
$c(x) = \frac{1}{\pi(1+x^2)}$ .
```

But what is really important to us is not so much that the density function of $\mathcal{D}_p$ be expressible in closed form, but that it be easy to generate random samples drawn from $\mathcal{D}_p$. The Chambers-Mallows-Stuck method [CMS76] gives us the following simple algorithm. Let

```
$X = \frac{\sin(p\theta)}{(\cos \theta)^{1/p}} \left( \frac{\cos((1-p)\theta)}{\ln(1/r)} \right)^{(1-p)/p}$ ,
```

where $(\theta, r) \in [-\pi/2, \pi/2] \times [0, 1]$. Then the distribution of $X$ is $p$-stable.

Replacing $\mathcal{N}(0, 1)$ with $\mathcal{D}_p$ in the above pseudocode, where $\mathcal{D}_p$ is $p$-stable, allows us to generate a random variable distributed according to $\mathcal{D}_p$ “scaled” by $\|f\|_p$. Note that the scaling factor $\|f\|_p$ is the quantity we want to estimate. To estimate it, we shall simply take the median of a number of samples from the scaled distribution, i.e., we shall maintain a sketch consisting of several copies of the basic sketch and output the median of (the absolute values of) the entries of the sketch vector. Here is our final “idealized” sketch.

```
Algorithm 13 Indyk's sketch for \(\ell_p\) estimation
Initialize:
1: \(M[1 \dots t][1 \dots n] \leftarrow tn\) independent samples from \(\mathcal{D}_p\), where \(t = O(\epsilon^{-2} \log(\delta^{-1}))\)
2: \(z[1 \dots t] \leftarrow \vec{0}\)
Process (token \((j, c)\)):
3: for \(i = 1\) to \(t\) do
4: \(z[i] \leftarrow z[i] + c M[i][j]\)
Output: \(\text{median}_{1 \le i \le t} |z_i| / \text{median}(|\mathcal{D}_p|)\)
```

## 8.3 The Median of a Distribution and its Estimation

To analyze this algorithm, we need the concept of the median of a probability distribution over the reals. Let \(\mathcal{D}\) be an absolutely continuous distribution, let \(\phi\) be its density function, and let \(X \sim \mathcal{D}\). A median of \(\mathcal{D}\) is a real number \(\mu\) that satisfies
\[
\frac{1}{2} = \mathbb{P}\{X \le \mu\} = \int_{-\infty}^{\mu} \phi(x) \, dx.
\]

The distributions that we are concerned with here are nice enough to have uniquely defined medians; we will simply speak of *the* median of a distribution. For such a distribution \(\mathcal{D}\), we will denote this unique median as \(\text{median}(\mathcal{D})\).

For a distribution \(\mathcal{D}\), with density function \(\phi\), we denote by \(|\mathcal{D}|\) the distribution of the absolute value of a random variable drawn from \(\mathcal{D}\). It is easy to show that the density function of \(|\mathcal{D}|\) is \(\psi\), where
\[
\psi(x) = \begin{cases} 2\phi(x), & \text{if } x \ge 0 \\ 0, & \text{if } x < 0. \end{cases}
\]

For \(p \in (0, 2]\) and \(c \in \mathbb{R}\), let \(\phi_{p,c}\) denote the density function of the distribution of \(c|X|\), where \(X \sim \mathcal{D}_p\), and let \(\mu_{p,c}\) denote the median of this distribution. Note that
\[
\phi_{p,c}(x) = \frac{1}{c} \phi_{p,1}\left(\frac{x}{c}\right), \quad \text{and} \quad \mu_{p,c} = c\mu_{p,1}.
\]

Let \(Z_t\) denote the final value of \(z\) after Algorithm 13 has processed \(\sigma\). By the earlier discussion, and the definition of \(p\)-stability, we see that \(Z_t \equiv \|f\|_p Z\), where \(Z \sim \mathcal{D}_p\). Therefore, \(|Z_t|/\text{median}(|\mathcal{D}_p|)\) has a distribution whose density function is \(\phi_{p,\lambda}\), where \(\lambda = \|f\|_p / \text{median}(|\mathcal{D}_p|) = \|f\|_p / \mu_{p,1}\). Thus, the median of this distribution is \(\mu_{p,\lambda} = \lambda \mu_{p,1} = \|f\|_p\).

The algorithm—which seeks to estimate \(\|f\|_p\)—can thus be seen as attempting to estimate the median of an appropriate distribution by drawing \(t = O(\epsilon^{-2} \log \delta^{-1})\) samples from it and outputting the *sample median*. We now show that this does give a fairly accurate estimate.

## 8.4 The Accuracy of the Estimate

> **Lemma 8.4.1.** Let \(\epsilon > 0\), and let \(\mathcal{D}\) be a distribution over \(\mathbb{R}\) with density function \(\phi\), and with a unique median \(\mu > 0\). Suppose that \(\phi\) is absolutely continuous on \((1-\epsilon)\mu, (1+\epsilon)\mu]\) and let \(\phi_k = \min\{\phi(z) : z \in [(1-\epsilon)\mu, (1+\epsilon)\mu]\}\). Let \(Y = \text{median}_{1 \le i \le t} Z_i\), where \(Z_1, \dots, Z_t\) are independent samples from \(\mathcal{D}\). Then
> \[
> \mathbb{P}\left\{ |Y - \mu| \ge \epsilon \mu \right\} \le 2 \exp\left( -\frac{2}{3} \epsilon^2 \mu^2 \phi_k^2 \right).
> \]

Proof. We bound \(\mathbb{P}\{Y < (1-\epsilon)\mu\}\) from above. A similar argument bounds \(\mathbb{P}\{Y > (1+\epsilon)\mu\}\) and to complete the proof we just add the two bounds.

Let \(\Phi(y) = \int_{-\infty}^y \phi(z) dz\) be the cumulative distribution function of \(\mathcal{D}\). Then, for each \(i \in [t]\), we have

\(\mathbb{P}\{Z_i < (1-\epsilon)\mu\} = \int_{-\infty}^{\mu} \phi(z) dz - \int_{(1-\epsilon)\mu}^{\mu} \phi(z) dz\)
\(= \frac{1}{2} - \Phi(\mu) + \Phi((1-\epsilon)\mu)\)
\(= \frac{1}{2} - \epsilon \mu \Phi(\xi),\)

for some \(\xi \in [(1-\epsilon)\mu, \mu]\), where the last step uses the mean value theorem and the fundamental theorem of calculus: \(\Phi' = \phi\). Let \(\alpha\) be defined by

\(\left(\frac{1}{2} - \epsilon \mu \Phi(\xi)\right)(1+\alpha) = \frac{1}{2}.\) (8.1)

Let \(N = |\{i \in [t] : Z_i < (1-\epsilon)\mu\}|\). By linearity of expectation, we have \(\mathbb{E}N = (\frac{1}{2} - \epsilon \mu \Phi(\xi))t\). If the sample median, \(Y\), falls below a limit \(\lambda\), then at least half the \(Z_i\)’s must fall below \(\lambda\). Therefore

\(\mathbb{P}\{Y < (1-\epsilon)\mu\} \le \mathbb{P}\{N \ge t/2\} = \mathbb{P}\{N \ge (1+\alpha)\mathbb{E}N\} \le \exp(-\mathbb{E}N\alpha^2/3),\)

by a standard Chernoff bound. Now, from (8.1), we derive \(\mathbb{E}N\alpha = \epsilon \mu \Phi(\xi)t\) and \(\alpha \ge 2\epsilon \mu \Phi(\xi)\). Therefore

\(\mathbb{P}\{Y < (1-\epsilon)\mu\} \le \exp\left(-\frac{2}{3}\epsilon^2 \mu^2 \Phi^2(\xi)t^2\right) \le \exp\left(-\frac{2}{3}\epsilon^2 \mu^2 \Phi^2 t\right).\)

To apply the above lemma to our situation we need an estimate for \(\Phi\). We will be using the lemma with \(\phi = \phi_{p,\lambda}\) and \(\mu = \mu_{p,\lambda} = \|f\|_p\), where \(\lambda = \|f\|_p / \mu_{p,1}\). Therefore,

\(\mu \Phi_\mu = \mu_{p,\lambda} \cdot \min\{\phi_{p,\lambda}(z) : z \in [(1-\epsilon)\mu_{p,\lambda}, (1+\epsilon)\mu_{p,\lambda}]\}\)
\(= \lambda \mu_{p,1} \cdot \min\left\{\frac{1}{\lambda} \phi_{p,1}\left(\frac{z}{\lambda}\right) : z \in [(1-\epsilon)\lambda \mu_{p,1}, (1+\epsilon)\lambda \mu_{p,1}]\right\}\)
\(= \mu_{p,1} \cdot \min\{\phi_{p,1}(y) : y \in [(1-\epsilon)\mu_{p,1}, (1+\epsilon)\mu_{p,1}]\},\)

which is a constant depending only on \(p\): call it \(\epsilon_p\). Thus, by Lemma 8.4.1, the output \(Y\) of the algorithm satisfies

\(\mathbb{P}\left\{|Y - \|f\|_p| \ge \epsilon \|f\|_p\right\} \le \exp\left(-\frac{2}{3}\epsilon^2 \epsilon_p^2 t\right) \le \delta,\)

for the setting \(t = (3/(2\epsilon_p^2))\epsilon^{-2} \log(\delta^{-1})\).

## 8.5 Annoying Technical Details

There are two glaring issues with the “idealized” sketch we have just discussed and proven correct. As stated, we do not have a proper algorithm to implement the sketch, because

- the sketch uses real numbers, and algorithms can only do bounded-precision arithmetic; and
- the sketch depends on a huge matrix — with \(n\) columns — that does not have a convenient implicit representation.

We will not go into the details of how these matters are resolved, but here is an outline.

We can approximate all real numbers involved by rational numbers with sufficient precision, while affecting the output by only a small amount. The number of bits required per entry of the matrix \(M\) is only logarithmic in \(n\), \(1/\epsilon\) and \(1/\delta\).

We can avoid storing the matrix \(M\) explicitly by using a pseudorandom generator (PRG) designed to work with space-bounded algorithms. One such generator is given by a theorem of Nisan [Nis90]. Upon reading an update to a token \(j\), we use the PRG (seeded with \(j\) plus the initial random seed) to generate the \(j\)th column of \(M\). This transformation blows up the space usage by a factor logarithmic in \(n\) and adds \(1/n\) to the error probability.
