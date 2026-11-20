Let \(\Phi(y) = \int_{-\infty}^y \phi(z) dz\) be the cumulative distribution function of \(\mathscr{D}\). Then, for each \(i \in [t]\), we have

\(\mathbb{P}[|Z_i < (1-\epsilon)\mu| = \int_{-\infty}^{\mu} \phi(z) dz - \int_{(1-\epsilon)\mu}^{\mu} \phi(z) dz\)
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

# ## 8.5 Annoying Technical Details

There are two glaring issues with the “idealized” sketch we have just discussed and proven correct. As stated, we do not have a proper algorithm to implement the sketch, because

+   • the sketch uses real numbers, and algorithms can only do bounded-precision arithmetic; and

+   • the sketch depends on a huge matrix — with \(n\) columns — that does not have a convenient implicit representation.

We will not go into the details of how these matters are resolved, but here is an outline.

We can approximate all real numbers involved by rational numbers with sufficient precision, while affecting the output by only a small amount. The number of bits required per entry of the matrix \(M\) is only logarithmic in \(n\), \(1/\epsilon\) and \(1/\delta\).

We can avoid storing the matrix \(M\) explicitly by using a pseudorandom generator (PRG) designed to work with space-bounded algorithms. One such generator is given by a theorem of Nisan [Nis90]. Upon reading an update to a token \(j\), we use the PRG (seeded with \(j\) plus the initial random seed) to generate the \(j\)th column of \(M\). This transformation blows up the space usage by a factor logarithmic in \(n\) and adds \(1/n\) to the error probability.