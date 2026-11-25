
overloaded to allow for early exercise and similar path conditions.2 This results in the path conditions being applied in a naive manner, i.e. at each node in the finite difference grid the state variable x as defined in (5.3) below is converted into the corresponding value S of the underlying asset and the path condition (such as early exercise if the payoff of immediate exercise exceeds the continuation value, i.e. the value of holding on to the option) is evaluated based on this S. There are more sophisticated methods of adapting finite difference schemes to the free boundary problem of early exercise, which will not be covered here.3

The three finite difference schemes described below are implemented in a class hierarchy, with the simplest scheme (the “explicit” scheme) forming the base class FiniteDifference, from which ImplicitFiniteDifference and CrankNicolson are derived. The public class declarations are given in Listings 5.3, 5.6 and 5.7 — note that the implementations of the schemes only differ in the class constructors and in the member functions rollBack(). Given that all schemes calculate the solution of the PDE on an entire grid of states j, it is easy to extract the finite difference approximations for the hedge sensitivities delta and gamma. The member functions delta() and gamma() will report these values for the central (at-the-money) state in the current time slice. The time of the current slice depends on the previous call of rollBack(), and calling delta() or gamma() typically only makes sense if we previously “rolled back” through the grid all the way to time zero, in which case the initial-time hedge sensitivities will be reported.

## 5.2 The explicit finite difference method

Consider equation (4.9), the Black/Scholes PDE,

```
\partial_1 C(t, S(t)) + \frac{1}{2} \partial_{2,2} C(t, S(t)) S(t)^2 \sigma^2 = r(C(t, S(t)) - \partial_2 C(t, S(t)) S(t))
```

Allowing for a constant dividend yield $\delta$, this becomes

```
\partial_1 C(t, S(t)) + \frac{1}{2} \partial_{2,2} C(t, S(t)) S(t)^2 \sigma^2 = r(C(t, S(t)) - (r - \delta) \partial_2 C(t, S(t)) S(t))
```

and changing variables to $x = \ln S$ and defining $\nu := r - \delta$ yields a PDE with constant coefficients,

```
-\partial_t C(t, x(t)) = \frac{1}{2} \sigma^2 \partial_{2,2} C(t, x(t)) + \nu \partial_2 C(t, x(t)) - r C(t, x(t)) \quad (5.3)
```

i.e. there is no dependence of $x$ and $t$ outside of $C$ and its partial derivatives. Approximating the partial derivative with respect to $t$ by a forward difference quotient and the partial derivatives with respect to $x$ by central difference

```
class FiniteDifference {
public:
    FiniteDifference(const BlackScholesAsset& xS, double xr,
                     double xt, int xN, int xM);
    //// Calculate the value of the underlying asset at a given
    //// grid point.
    inline double underlying(int i, ////< Time index
                             int j ////< State index
                             ) const;
    inline void underlying(int i, Array<double,1>& u) const;
    inline void apply_payoff(int i, boost::function<double (double)> f);
    virtual void rollback(int from, int to);
    //// Rollback with early exercise or similar condition.
    virtual void rollback(int from, int to,
                          boost::function<double (double,double)> f);
    inline double result() const { return gridSlice(Nj); };
    double delta() const;
    double gamma() const;
};
```

Listing 5.3: Public interface of the FiniteDifference class

quotients, one obtains

\[ - \frac{C_{i+1,j} - C_{i,j}}{\Delta t} = \frac{1}{2} \sigma^2 \frac{C_{i+1,j+1} - 2C_{i+1,j} + C_{i+1,j-1}}{\Delta x^2} + \nu \frac{C_{i+1,j+1} - C_{i+1,j-1}}{2\Delta x} - r C_{i+1,j} \quad (5.4) \]

where \( C_{i,j} = C(t_i, x_j) \) with \( t_{i+1} = t_i + \Delta t \) and \( x_{j+1} = x_j + \Delta x \) for all \( i \) and \( j \). Following the presentation in Clewlow and Strickland (1998), this can be written as

\[ \begin{aligned} C_{i,j} &= p_u C_{i+1,j+1} + p_m C_{i+1,j} + p_d C_{i+1,j-1} \quad (5.5) \\ p_u &= \Delta t \left( \frac{\sigma^2}{2\Delta x^2} + \frac{\nu}{2\Delta x} \right) \\ p_m &= 1 - \Delta t \frac{\sigma^2}{\Delta x^2} - r \Delta t \\ p_d &= \Delta t \left( \frac{\sigma^2}{2\Delta x^2} - \frac{\nu}{2\Delta x} \right) \end{aligned} \]

“Rolling back” in this manner from time \( t_{i+1} \) to time \( t_i \) is implemented in the member function rollback() of the class FiniteDifference (see Listing 5.4). In the limit, (5.5) is equivalent to taking discounted expectations in a (trinomial) lattice. Also, this would be true at any level of discretisation if one

4 See also the C++ source file FiniteDifference.cpp on the website.

```
void FiniteDifference::rollback(int from,int to)
{
    int i,j;
    for (i=from-1;i>=to;i--) {
        for (j=1;j<2*Nj-1;j++) {
            tmp(j) = pu * gridslice(j+1) + pm * gridslice(j)
                + pd * gridslice(j-1);
            gridslice = tmp;
        }
        // boundary conditions
        boundary_condition(gridslice); }
}
```

Listing 5.4: “Rolling back” through the explicit finite difference grid.

approximates \(rC(t,x(t))\) in (5.3) by \(rC_{i,j}\) instead of \(rC_{i+1,j}\) as in (5.4), i.e.

\(-\frac{C_{i+1,j} - C_{i,j}}{\Delta t} = \frac{1}{2}\sigma^2 \frac{C_{i+1,j+1} - 2C_{i+1,j} + C_{i+1,j-1}}{\Delta x^2} + \nu \frac{C_{i+1,j+1} - C_{i+1,j-1}}{2\Delta x} - rC_{i,j}\) (5.6)

which yields

\(C_{i,j} = \frac{1}{1+r\Delta t}(p_u C_{i+1,j+1} + p_m C_{i+1,j} + p_d C_{i+1,j-1})\) (5.7)

\(p_u = \frac{1}{2}\Delta t \left( \frac{\sigma^2}{\Delta x^2} + \frac{\nu}{\Delta x} \right)\)

\(p_m = 1 - \Delta t \frac{\sigma^2}{\Delta x^2}\)

\(p_d = \frac{1}{2}\Delta t \left( \frac{\sigma^2}{\Delta x^2} - \frac{\nu}{\Delta x} \right)\)

The implementation in the class `FiniteDifference`, however, uses the representation (5.5), for which \(p_u\), \(p_m\) and \(p_d\) are initialised in the constructor. Furthermore, the constructor sets up the \((\Delta t, \Delta x)\) grid on which the finite difference scheme operates.

This is where some care must be taken to ensure that the scheme converges. For the purpose of the present argument, set \(C_{i,j}\) to zero for any \(j\) beyond the grid boundary. Then (5.7) can be written in matrix form as

\(C_{i,:} = A C_{i+1,:}.\) (5.8)

```
FiniteDifference::
FiniteDifference(const double r,double T,int N,int M)
{
    // precompute constants
    double sig = S.volatility(0.0,T);
    dt = T / N;
    nu = r - 0.5 * sig*sig;
    // Adjust nu for dividend yield - note that average dividend yield
    // over the life of the option is used. This is OK for European
    // options, but inaccurate for path-dependent (including American)
    // options when dividends actually are time-varying. */
    nu -= S.dividendYield(0.0,T);
    dx = sig * std::sqrt(3.0 * dt);
    edx = std::exp(dx);
    double sigx = sig/dx;
    sigxdx = sigx;
    pu = 0.5 * dt * (sigx + nu / dx);
    pm = 1.0 - dt * sigx - r * dt;
    pd = 0.5 * dt * (sigx - nu / dx);
}
```

Listing 5.5: Constructor of the class FiniteDifference.

where

\( A = \begin{pmatrix} p_m & p_u & 0 & 0 & \cdots & 0 & 0 \\ p_d & p_m & p_u & 0 & \cdots & 0 & 0 \\ 0 & p_d & p_m & p_u & \cdots & 0 & 0 \\ \vdots & \vdots & \ddots & \ddots & \ddots & \vdots & \vdots \\ 0 & 0 & \cdots & 0 & p_d & p_m & p_u \\ 0 & 0 & \cdots & 0 & 0 & p_d & p_m \end{pmatrix} \)

Thus we have

\( C_{0,-} = A^k C_{k,-}. \tag{5.9} \)

for rolling back the values in some arbitrary time step \( k \) to time zero. Inevitably, the \( C_{k,-} \) will depart from the “true,” theoretical \( C_k \) by some numerical error \( e_{k,-} \). Considering only this error at time \( k \), (5.9) becomes

\( C_{0,-} = A^k(C_{k,-} + e_{k,-}) \tag{5.10} \)

i.e. \( C_{0,-} \) will be subject to the error \( A^k e_{k,-} \). The question is therefore whether multiplication by \( A^k \) dampens or exacerbates the error, and only in the former

case can the scheme be considered stable. To answer this question, Seydel (2006) provides two useful lemmas from linear algebra.5

### Lemma 5.1

Define \(\rho(A)\) as the spectral radius of the \(M \times M\) matrix \(A\),

\(\rho(A) := \max_i |\lambda_i^A|\)

where \(\lambda_1^A, \dots, \lambda_M^A\) are the eigenvalues of \(A\). Then

\(\rho(A) < 1 \Leftrightarrow A^k z \to 0 \text{ for all } z \text{ and } k \to \infty \Leftrightarrow \lim_{k \to \infty} \{(A^k)_{ji}\} = 0\)

Therefore the error in (5.10) is damped if the largest absolute eigenvalue of \(A\) is less than 1. In order to derive a sufficient condition on \(\Delta x\) to ensure this, we use

### Lemma 5.2

Let \(G = \begin{pmatrix} \alpha & \beta & 0 \\ \gamma & \ddots & \ddots & 0 \\ \vdots & \ddots & \ddots & \beta \\ 0 & & \gamma & \alpha \end{pmatrix}\) be an \(M \times M\) matrix.

The eigenvalues \(\lambda_j^G\) and the eigenvectors \(v^{(j)}\) of \(G\) are

\(\lambda_j^G = \alpha + 2\beta \sqrt{\frac{\gamma}{\beta}} \cos \frac{j\pi}{M+1}, \quad j=1, \dots, M\)

\(v^{(j)} = \left( \sqrt{\frac{\gamma}{\beta}} \sin \frac{j\pi}{M+1}, \left( \sqrt{\frac{\gamma}{\beta}} \right)^2 \sin \frac{2j\pi}{M+1} \dots \left( \sqrt{\frac{\gamma}{\beta}} \right)^M \sin \frac{Mj\pi}{M+1} \right)\)

Thus the error is damped if

\(\left| p_m + 2p_u \sqrt{\frac{p_d}{p_u}} \cos \frac{j\pi}{M+1} \right| < 1 \quad \forall 1 \le k \le M \Leftrightarrow |p_m + 2\sqrt{p_d p_u}| < 1 \quad \forall 1 \le k \le M\)

Inserting (5.7), this becomes

\(\left| 1 - \Delta t \frac{\sigma^2}{\Delta x^2} \pm \Delta t \left( \frac{ \left( \frac{\sigma^2}{\Delta x^2} \right)^2 - \frac{\nu^2}{\Delta x^2} }{\Delta x^2} \right) \right| < 1 \Leftrightarrow \begin{cases} \sqrt{ \left( \frac{\sigma^2}{\Delta x^2} \right)^2 - \frac{\nu^2}{\Delta x^2} } < \frac{\sigma^2}{\Delta x^2} \\ \Delta t \sqrt{ \left( \frac{\sigma^2}{\Delta x^2} \right)^2 - \frac{\nu^2}{\Delta x^2} } < 2 - \Delta t \frac{\sigma^2}{\Delta x^2} \end{cases}\)
