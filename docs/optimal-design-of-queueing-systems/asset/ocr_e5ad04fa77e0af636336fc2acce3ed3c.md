By virtue of Theorems 3.3 and 3.4, we have the following necessary and sufficient stability condition for our M/GI/1 setting:

(\mu - \lambda_1^*)^2 \ge \tau\omega / (2 - \omega). \tag{3.19}

The condition (3.19) is satisfied for \(\lambda_\mu^* < \mu\) if and only if

\lambda_\mu^* \le \mu - [\tau\omega / (2 - \omega)]^{1/2}. \tag{3.20}

Using the closed form expression (3.15) for \(\lambda_\mu^*\) in this stability condition (3.20), we obtain the following result.

**Lemma 3.8** The equilibrium \(\lambda_\mu^*\) is stable if and only if \(\kappa_\mu \ge \kappa\), where

\kappa := -2(1 - \omega)\tau / [\omega((2 - \omega))]^{1/2} < 0.

Lemma 3.8 is now used to establish a stability threshold for the admission fee \(\delta\).

**Theorem 3.9** For the M/GI/1 queue with uniform distribution of service value and linear waiting costs, the interior equilibrium (3.16) is stable if and only if \(\delta \ge \tilde{\delta}\), where

\tilde{\delta} := a - (\mu - \kappa)/\Lambda'' - \beta'h/\mu < a ,

with \(\Lambda'' := \Lambda/(a - d)\).

Since \(\mu > 0\), the stability condition \(\kappa_\mu \ge \kappa\) of Lemma 3.8 can be written \(\mu/\mu_\mu \ge \mu_\kappa\), or simply as the quadratic condition \(\hat{\phi}(\mu) \ge 0\), where \(\hat{\phi}(\mu) := \mu^2 - (N' + \kappa)\mu + \beta'\Lambda'\mu\). If real-valued roots for \(\hat{\phi}(\mu)\) exist, then the bifurcation values are given by

\hat{\mu}_\pm := (N' + \kappa \pm [(N' + \kappa)^2 - 4\beta'\Lambda'\mu]^{1/2})/2. \tag{3.21}

The convexity of \(\hat{\phi}(\mu)\) then implies that \(\hat{\phi}(\mu) \ge 0\) if and only if \(\mu \le \hat{\mu}_-\) or \(\mu \ge \hat{\mu}_+\), providing the following necessary and sufficient stability conditions on the service capacity \(\mu\).

**Theorem 3.10** For the M/GI/1 queue with uniform distribution of service value and linear waiting costs, the interior equilibrium (3.16) is stable if and only if \(\mu \notin (\hat{\mu}_-, \hat{\mu}_+)\).

# 3.2.2.2 Period Doubling

We would like to now characterize the behavior about these bifurcation points. Under adaptive expectations, we would like to know if a period doubling occurs at the bifurcation point from which a stable 2-cycle emerges.

**Lemma 3.11** The bifurcation values \(\hat{\mu}_- < \hat{\mu}_+\) satisfy

+   1. \(\hat{\mu}_-^2 < \beta'N'\mu < \hat{\mu}_+^2\).

+   2. \(\frac{\partial}{\partial\mu} \lambda_N^*|_{\mu=\hat{\mu}_-} > 1 \text{ and } \frac{\partial}{\partial\mu} \lambda_N^*|_{\mu=\hat{\mu}_+} < 1\).