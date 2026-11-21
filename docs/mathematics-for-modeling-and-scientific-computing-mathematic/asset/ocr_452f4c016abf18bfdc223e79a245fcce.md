Now, since $\frac{d}{dt}q(t)$ and $\ell = q(t) \wedge \frac{d}{dt}q(t)$ are orthogonal, we have $|rac{d}{dt}q(t) \wedge \ell| = |\frac{d}{dt}q(t)||\ell|$ while $q(t) \cdot (\frac{d}{dt}q(t) \wedge \ell) = q(t) \cdot (\frac{d}{dt}q(t)) \cdot \ell = \ell \cdot \ell = |\ell|^2$. It follows that

$|A|^2 = \frac{1}{\mu^2} |\frac{d}{dt}q(t)|^2 |q|^2 + 1 = \frac{2|q|^2}{\mu|q(t)|}$
$= 1 + \frac{|\ell|^2}{\mu^2} \left( |\frac{d}{dt}q(t)|^2 - \frac{2\mu}{\mu^2} \right) = 1 + 2E \frac{|\ell|^2}{\mu^2},$

which is therefore a positive quantity (even if we can have $E < 0$). However, we will distinguish the case where $E > 0$ and therefore $|A| > 1$, and the case in which $E < 0$ and thus $|A| < 1$.

We thus calculate $q(t) \cdot A = \frac{1}{\mu}q(t) \cdot (\frac{d}{dt}q(t) \wedge \ell) - q(t) \cdot \frac{q(t)}{|q(t)|} = \frac{1}{\mu}q(t) \wedge \frac{d}{dt}q(t) \cdot \ell - |q(t)| = \frac{|\ell|^2}{\mu} - |q(t)|$, which leads to the relation

$|q(t)| = |A| \left( \frac{|\ell|^2}{\mu|A|} - q(t) \cdot \frac{A}{|A|} \right).$ [1.38]

It remains to show that this equality is indeed the equation of a conic section. We introduce an orthonormal vector system $(O, i, j)$. We identify $q(t)$ with the vector $OQ(t)$, where $Q(t)$ denote the position of the planet at the instant $t$ in that frame, and we have $|q(t)| = \text{dist}(O, Q(t))$. Let $F$ be the point with coordinates $(\frac{|\ell|^2}{\mu|A|}, 0)$. We let $\mathcal{D}$ denote the line that passes through $F$ whose direction vector is orthogonal to $A$. The distance from $Q(t)$ to $\mathcal{D}$ is thus given by $\text{dist}(Q(t), \mathcal{D}) = \min\{|MQ(t)|, M \in \mathcal{D}\} = |OF| + |P(t)Q(t)|$, where $P(t)$ is the orthogonal projection of $Q(t)$ on the line that passes through $O$, in a direction orthogonal to $A$. Therefore,

$\text{dist}(Q(t), \mathcal{D}) = \frac{|\ell|^2}{\mu|A|} - OQ(t) \cdot \frac{A}{|A|}.$

We can also describe $Q(t)$ using the orthonormal basis for which $\frac{A}{|A|}$ is the first vector. We write $x(t) = q(t) \cdot \frac{A}{|A|}$ and let $y(t)$ denote the second coordinate of $Q(t)$ in that basis. The relation (1.38) can be written as $\sqrt{x(t)^2 + y(t)^2} = |A|(K - x(t))$, with $K = \frac{|\ell|^2}{\mu|A|} = \frac{2E}{|A|^2}(|A|^2 - 1)$. Let $z = K\frac{|A|^2}{|A|^2 - 1}$. We write $X(t) = x(t) - z$ and $Y(t) = y(t)$. We obtain

$(X(t) + z)^2 + Y(t)^2 = |A|^2(K - X(t) - z)^2 = |A|^2(X(t) + z/|A|^2)^2,$

which leads to

$X(t)^2 \frac{(1-|A|^2)^2}{|A|^2 K^2} + Y(t)^2 \frac{1-|A|^2}{|A|^2 K^2} = 1.$