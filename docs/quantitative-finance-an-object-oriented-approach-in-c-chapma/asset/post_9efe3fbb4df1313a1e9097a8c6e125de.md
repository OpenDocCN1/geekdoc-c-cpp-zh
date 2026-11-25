
Note that unless the interest rate $r$ is extremely high,

$$
\frac{\sigma^2}{\Delta x^2} > \frac{\nu}{\Delta x}
$$

for any meaningful refinement of the grid, so the first of these two inequalities will hold. For the second inequality, we have

$$
\Delta t \sqrt{\left(\frac{\sigma^2}{\Delta x^2}\right)^2 - \frac{\nu^2}{\Delta x^2}} - 2 < \Delta t \frac{\sigma^2}{\Delta x^2} \Leftrightarrow \frac{\sigma^2}{\Delta x^2} \le \frac{1}{\Delta t} \Leftrightarrow \Delta x \ge \sigma \sqrt{\Delta t}
$$

Therefore, refining the state space grid by halving $\Delta x$ requires refining the timeline by a factor of four, which increases the computational effort substantially. For this reason, one may prefer unconditionally stable methods such as the implicit finite difference and Crank/Nicolson schemes described below. The constructor of `FiniteDifference` follows Clewlow and Strickland (1998) and sets

$$
\Delta x = \sigma \sqrt{3 \Delta t}
$$

Consider Listing 5.5. The constructor arguments are, respectively, the underlying `BlackScholesAsset`, the (constant) continuously compounded risk-free rate of interest $r$, the time horizon $T$, the number of time steps $N$ and the number $n$ of $\Delta x$ space steps to either side of the initial price of the underlying asset. Thus $\Delta t = T/N$ and $M$ (the number of states in the grid at each time point) is equal to $2n+1$. When rolling back through the grid, these states will be held in the `Array` gridslice.

The constructor of `FiniteDifference` also sets the `boundary_condition` to linear extrapolation. A boundary condition is necessary for calculating the values in the outermost states of the grid when rolling backwards, i.e. (5.7) is not used to calculate these outermost states (see the inner `for` loop in Listing 5.4), because this would require values of $C$ on the right hand side of the equation, which are beyond the edge of the grid. Instead, these are calculated by applying the `boundary_condition` to the `gridslice`, i.e. in the present case of linear extrapolation,

$$
C_{i,0} = C_{i,1} + (C_{i,1} - C_{i,2}) \\ C_{i,2n} = C_{i,2n-1} + (C_{i,2n-1} - C_{i,2n-2})
$$

## 5.3 The implicit finite difference method

This method replaces the finite differences with respect to the state variable $x$ at time $i+1$ in (5.6) by the corresponding finite differences at time $i$, i.e.

$$
- \frac{C_{i+1,j} - C_{i,j}}{\Delta t} = \frac{1}{2} \sigma^2 \frac{C_{i,j+1} - 2C_{i,j} + C_{i,j-1}}{\Delta x^2} + \nu \frac{C_{i,j+1} - C_{i,j-1}}{2\Delta x} - r C_{i,j} \quad (5.11)
$$

```cpp
class ImplicitFiniteDifference : public FiniteDifference {
public:
ImplicitFiniteDifference(const BlackScholesAsset& xS,
double xr, double xT, int xN, int xNj);
virtual void rollback(int from, int to);
// Rollback with early exercise (or similar) condition.
virtual void rollback(int from, int to,
boost::function<double (double,double)> f);
};
```

Listing 5.6: Public interface of the ImplicitFiniteDifference class

Collecting terms as before, this gives

$$
C_{i+1,j} = p_u C_{i,j+1} + p_m C_{i,j} + p_d C_{i,j-1} \quad (5.12)
$$

$$
p_u = -\frac{1}{2} \Delta t \left( \frac{\sigma^2}{\Delta x^2} + \frac{\nu}{\Delta x} \right)
$$

$$
p_m = 1 + \Delta t \frac{\sigma^2}{\Delta x^2} + r \Delta t
$$

$$
p_d = -\frac{1}{2} \Delta t \left( \frac{\sigma^2}{\Delta x^2} - \frac{\nu}{\Delta x} \right)
$$

where the coefficients $p$ can no longer be interpreted as probabilities. Working backward through the grid, each equation (5.12) has three unknowns (the $C_i$ on the right hand side of the equation). However, if one views all states at a particular time $i$ in the grid simultaneously, at the edges of the grid setting

$$
C_{i,1} - C_{i,0} = C_{i+1,1} - C_{i+1,0}
$$

$$
C_{i,2n} - C_{i,2n-1} = C_{i+1,2n} - C_{i+1,2n-1} \quad (5.13)
$$

```cpp
class CrankNicolson : public FiniteDifference {
public:
    CrankNicolson(const BlackScholesAsset& xS,
                  double xr, double xT, int xN, int xM);
    virtual void rollback(int from, int to);
    // Rollback with early exercise (or similar) condition.
    virtual void rollback(int from, int to,
                          boost::function<double (double,double)> f);
};
```

Listing 5.7: Public interface of the CrankNicolson class

then one obtains the tridiagonal system of equations

$$
\begin{pmatrix} -1 & 1 & 0 & 0 & \cdots & 0 & 0 \\ p_d & p_m & p_u & 0 & \cdots & 0 & 0 \\ 0 & p_d & p_m & p_u & \cdots & 0 & 0 \\ \vdots & \vdots & \ddots & \ddots & \ddots & \vdots & \vdots \\ 0 & 0 & \cdots & 0 & p_d & p_m & p_u \\ 0 & 0 & \cdots & 0 & 0 & -1 & 1 \end{pmatrix} \begin{pmatrix} C_{i,0} \\ C_{i,1} \\ \vdots \\ \vdots \\ C_{i,2n-1} \\ C_{i,2n} \end{pmatrix} = \begin{pmatrix} C_{i+1,1} - C_{i+1,0} \\ C_{i+1,1} \\ \vdots \\ \vdots \\ C_{i+1,2n-1} \\ C_{i+1,2n} - C_{i+1,2n-1} \end{pmatrix}
$$

which must be solved for each time step. The coefficient matrix for this system of equations is set up in the constructor of the class ImplicitFiniteDifference, and the system is solved by calling

```
interface CLAPACK::SolveTridiagonal() (5.14)
```

(which wraps the appropriate CLAPACK library function) from the member function rollback()^6

## 5.4 The Crank/Nicolson scheme

Crank and Nicolson (1947) obtained a finite difference scheme, which like the implicit scheme is unconditionally stable, but achieves a better order of convergence (\(O(\Delta x^2)\) instead of \(O(\Delta t)\)) in the time dimension. Their basic idea is to average the forward and the backward difference methods, in effect approximating the space and time derivatives at \((i + \frac{1}{4})\). Again following the notation of Clewlow and Strickland (1998), this results in

6 See FiniteDifference.cpp on the website for the implementation details.

$$
-\frac{C_{i+1,j} - C_{i,j}}{\Delta t} = \frac{1}{2}\sigma^2 (C_{i+1,j+1} - 2C_{i+1,j} + C_{i+1,j-1}) + (C_{i,j+1} - 2C_{i,j} + C_{i,j-1}) \frac{1}{2\Delta x^2} + \nu \frac{(C_{i+1,j+1} - C_{i+1,j-1}) + (C_{i,j+1} - C_{i,j-1})}{4\Delta x} - r \frac{C_{i+1,j} + C_{i,j}}{2} \quad (5.15)
$$

Collecting terms as before, this gives

$$
p_u C_{i,j+1} + p_m C_{i,j} + p_d C_{i,j-1} = -p_u C_{i+1,j+1} - (p_m - 2)C_{i+1,j} - p_d C_{i+1,j-1}
$$

$$
p_u = -\frac{1}{4}\Delta t \left( \frac{\sigma^2}{\Delta x^2} + \frac{\nu}{\Delta x} \right)
$$

$$
p_m = 1 + \Delta t \frac{\sigma^2}{2\Delta x^2} + \frac{r \Delta t}{2}
$$

$$
p_d = -\frac{1}{4}\Delta t \left( \frac{\sigma^2}{\Delta x^2} - \frac{\nu}{\Delta x} \right)
$$

Using the same boundary conditions (5.13) as in the implicit scheme, this yields the tridiagonal system of equations

$$
\left( \begin{array}{ccccccc} -1 & 1 & 0 & 0 & \cdots & 0 & 0 \\ p_d & p_m & p_u & 0 & \cdots & 0 & 0 \\ 0 & p_d & p_m & p_u & \cdots & 0 & 0 \\ \vdots & \vdots & \ddots & \ddots & \ddots & \vdots & \vdots \\ 0 & 0 & \cdots & 0 & p_d & p_m & p_u \\ 0 & 0 & \cdots & 0 & 0 & -1 & 1 \end{array} \right) \left( \begin{array}{c} C_{i,0} \\ C_{i,1} \\ \vdots \\ \vdots \\ C_{i,2n-1} \\ C_{i,2n} \end{array} \right) = \left( \begin{array}{c} C_{i+1,1} - C_{i+1,0} \\ -p_u C_{i+1,2} - (p_m - 2)C_{i+1,1} - p_d C_{i+1,0} \\ \vdots \\ -p_u C_{i+1,2n} - (p_m - 2)C_{i+1,2n-1} - p_d C_{i+1,2n-2} \\ C_{i+1,2n} - C_{i+1,2n-1} \end{array} \right)
$$

As in the implicit scheme, the coefficient matrix for this system of equations is set up in the constructor of the class CrankNicolson, and solved for each time step in its member function rollback().

This page intentionally left blank

## Implied volatility and volatility smiles

Recall the Black and Scholes (1973) formula for a European call option in its simplest form,

$$
C(t) = X(t)N(h_1) - Ke^{-r(T-t)}N(h_2) \qquad (6.1)
$$

$$
h_{1,2} = \frac{\ln \frac{X(t)}{K} - r(T-t) \pm \frac{1}{2}\sigma_X^2(T-t)}{\sigma_X\sqrt{T-t}}
$$

on a non-dividend-paying asset $X(t)$ with constant (scalar) volatility $\sigma_X$, strike $K$, time to maturity $T-t$ and constant continuously compounded risk-free interest rate $r$. $K$ and $T-t$ are specified in the option contract, and $X(t)$ and $r$ can be assumed to be observable in the market. Only the volatility $\sigma_X$ is not directly observable. In the absence of any other market information, a simple approach would be to estimate it as the annualised standard deviation of past logarithmic returns of the underlying asset. However, if options on $X$ are liquidly traded, the option price $C(t)$ can be observed in the market, allowing us to invert the formula (6.1) to determine the *implied volatility* $\sigma_X$. Due to the highly non-linear way in which $\sigma_X$ enters (6.1), this cannot be done analytically, but because (6.1) is monotonic in $\sigma_X$, solving for $\sigma_X$ is a well-behaved fixed point problem with a unique solution (for any arbitrage-free option price $C(t)$). Thus it can be calculated using the `RootSearch` class template, as implemented in the member function `impliedVolatility()` of `BlackScholesAsset` (Listing 6.1), which is more general than (6.1) in that it allows for a term structure of interest rates and a term structure of dividend yields.

Using model parameters implied by liquid prices of derivative financial instruments is commonly called *model calibration*, as opposed to statistical *model estimation* based on past time series of underlying asset prices. When it comes to using a model to price other, less liquid derivatives relative to the market, the former is typically preferred. Firstly, this is because it ensures (within the assumptions of the model) that the pricing is arbitrage-free. Secondly, to the extent that liquid prices reflect an aggregation of the views of the market par-

1 As long as interest rates are deterministic, they need not be constant — $r$ can be interpreted as an “average” interest rate in the sense of the continuously compounded yield of a zero coupon bond maturing at time $T$. Even stochastic interest rates can be accommodated to a certain extent, see Chapter 8. Of course in practice there is some ambiguity as to which interest rate should be used for discounting option payoffs, but that discussion is beyond the present scope
2 For Black/Scholes option pricing in this case, see Chapter 4.
