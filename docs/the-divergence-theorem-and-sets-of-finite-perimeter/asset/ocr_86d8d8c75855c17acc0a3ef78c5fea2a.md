Observe $g(0)=0$, and define cones $C_{\pm}:=\{y\in\mathbb{R}^{n}:(\operatorname{Lip} g)|y|\leq\pm y_{n}\}$. Clearly $C_{+}\cap C\subset\Omega\cap C$ and $C_{-}\cap C\cap\Omega=\emptyset$. Since for each $s>0$,

$$\frac{|C_{\pm}\cap B(0,s)|}{|B(0,s)|}=c$$

where $0<c\leq1/2$, we see that $x\in\partial\Omega.$

# 4.2. Essential boundary

We establish some elementary facts about the essential boundaries of arbitrary subsets of $\mathbb{R}^{n}.$

**Observation 4.2.1.** If $A,B\Subset\mathbb{R}^{n}$, then

$$\partial_{*}(A\cup B)\cup\partial_{*}(A\cap B)\subset\partial_{*}(A-B)\subset\partial_{*}A\cup\partial_{*}B.$$

PROOF. By a direct calculation,

$\begin{gathered}\begin{aligned}\partial_{*}(A\cup B)&=\operatorname{cl}_{*}(A\cup B)-\operatorname{int}_{*}(A\cup B)\subset\operatorname{cl}_{*}A\cup\operatorname{cl}_{*}B-\operatorname{int}_{*}A\cup\operatorname{int}_{*}B\\&\subset(\operatorname{cl}_{*}A-\operatorname{int}_{*}A)\cup(\operatorname{cl}_{*}B-\operatorname{int}_{*}B)=\partial_{*}A\cup\partial_{*}B,\end{aligned}\\\begin{aligned}\partial_{*}(A\cap B)&=\operatorname{cl}_{*}(A\cap B)-\operatorname{int}_{*}(A\cap B)\subset\operatorname{cl}_{*}A\cap\operatorname{cl}_{*}B-\operatorname{int}_{*}A\cap\operatorname{int}_{*}B\\&\subset(\operatorname{cl}_{*}A-\operatorname{int}_{*}A)\cup(\operatorname{cl}_{*}B-\operatorname{int}_{*}B)=\partial_{*}A\cup\partial_{*}B.\end{aligned}\end{gathered}$

Since $\partial_{*}(A-B)=\partial_{*}[A\cap(\mathbb{R}^{n}-B)]$ and $\partial_{*}(\mathbb{R}^{n}-B)=\partial_{*}B$, the observation follows.

**Proposition 4.2.2.** If $\Omega\subset\mathbb{R}^{n}$ is an open set, then for each $E\Subset\mathbb{R}^{n}$,

$\begin{gathered}\begin{aligned}\operatorname{int}_{*}E\cap\Omega&=\operatorname{int}_{*}(E\cap\Omega)\cap\Omega,&\operatorname{cl}_{*}E\cap\Omega&=\operatorname{cl}_{*}(E\cap\Omega)\cap\Omega,\\\partial_{*}E\cap\Omega&=\partial_{*}(E\cap\Omega)\cap\Omega.\end{aligned}\end{gathered}$

PROOF. Since a direct verification shows

$\begin{gathered}\operatorname{int}_{*}E\cap\Omega\subset\operatorname{int}_{*}E\cap\operatorname{int}_{*}\Omega=\operatorname{int}_{*}(E\cap\Omega)\subset\operatorname{int}_{*}E,\\\operatorname{cl}_{*}E\cap\Omega\subset\operatorname{cl}_{*}(E\cap\Omega)\subset\operatorname{cl}_{*}E,\end{gathered}$

we obtain the first two equalities by intersecting with $\Omega$. The equality for essential boundaries follows.

The *shape* of a bounded set $C\Subset\mathbb{R}^{n}$ is the number

$$s(C):=\left\{\begin{array}{ll}\frac{|C|}{\alpha(n)|C|^{n}}&\text{if }d(C)>0,\\0&\text{otherwise.}\end{array}\right.$$ From the isodiametric inequality (1.4.2) we obtain $s(C)\leq\alpha(n)/2^{n}$. The bound is attained when $C$ is a ball.