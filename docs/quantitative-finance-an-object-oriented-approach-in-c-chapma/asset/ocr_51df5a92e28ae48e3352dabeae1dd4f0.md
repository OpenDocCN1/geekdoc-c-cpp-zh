```
FiniteDifference::
FiniteDifference(const double r,double T,int N,int M)
{
    // precompute constants
    double sgn = S.volatility(0.0,T);
    dt = T / N;
    nu = r - 0.5 * sgn*sgn;
    // Adjust nu for dividend yield - note that average dividend yield
    // over the life of the option is used. This is OK for European
    // options, but inaccurate for path-dependent (including American)
    // options when dividends actually are time-varying. */
    nu -= S.dividendYield(0.0,T);
    dx = sgn * std::sqrt(3.0 * dt);
    edx = std::exp(dx);
    double sgnx = sgn/dx;
    sgnxdx = sgnx;
    pu = 0.5 * dt * (sgnx + nu / dx);
    pm = 1.0 - dt * sgnx - r * dt;
    pd = 0.5 * dt * (sgnx - nu / dx);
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