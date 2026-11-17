
use harmonic components; in other words, they are different from the traditional trigonometric polynomials [11].

## 5.3 GMDH Harmonic

The real-world oscillating data are not exactly periodic, as they exhibit slightly periodic tendencies, and in the general case require descriptions by harmonics with unknown frequencies. There are three possibilities to consider when one tries to find which harmonics should enter the model:

- 1. Periodically oscillating series with repeating characteristics, which assume descriptions by sums of harmonically connected components \( H_i(t) \) (3) with multiple frequencies \( w_i = 2\pi i/N; 1 \le i \le h \);
- 2. Aperiodically oscillating series without repeating characteristics that can be expressed by sums of harmonics \( H_i(t) \); and
- 3. Series with non-multiple frequencies \( w_i \).

Having non-multiple frequencies means that the sum of harmonics is not a periodic function of \( t \); since the harmonics with arbitrary frequencies are not necessarily related, that is, they are not necessarily commensurable. The basis functions sin and cos applied with non-multiple frequencies are not orthogonal and attempts to model the data in this case can be performed by searching for the harmonics that build the closest function to the true one \( \bar{f}(x) \).

The function representations with harmonic terms, with non-multiple frequencies isolated using the discrete Fourier transform, are presented.

The underlying assumption is that a trigonometric function is a sum of harmonics:

\[
T(t) = \sum_{i=1}^{h} [A_i \sin(w_i t) + B_i \cos(w_i t)] \quad (5.6)
\]

where: \( A_i \) and \( B_i \) are the real-valued harmonic amplitudes and the number of harmonics \( h \) is bounded by \( \max(h) \le N/3 \), since three unknowns \( w_i, A_i, B_i \) are involved.

The possible harmonics to enter the model are derived analytically in two steps ([12] page 462):

- Step 1: Calculation of the non-multiple approximate frequencies \( w_i, 1 \le i \le h \), of each harmonic \( i \); and
- Step 2: Estimation of the coefficients \( A_i \) and \( B_i \), which enables us to determine the amplitudes \( C_i \) and the phases \( \varphi_i \) for computing the separate harmonics using the cosine equation \( C_i \cos(w_i t - \varphi_i) \).

### 5.3.1 Calculation of the non-multiple frequencies

The non-multiple frequencies \( w_i \) can be determined from an \( h \)th degree algebraic equation which is derived from \( T(t) \) (Eq. 5.6) (Appendix A). The derivation includes finding weighting coefficients \( \alpha_q \in R \) using lagged series values, substituting these coefficients \( \alpha_q \) to instantiate the algebraic equation and then solving it for \( w_i \) [3, 12]. The weighting coefficients \( \alpha_q, 0 \le q \le h-1 \) are estimated by solving the following system of \( N-2h \) equations by applying the least-squares technique:

\[
\sum_{q=0}^{h-1} \alpha_q(y_{t+q} + y_{t-q}) = y_{t+h} + y_{t-h} \quad (5.7)
\]

where: \( y_t \) denotes the \( t \)th value from the given series and the range is \( t = h+1, \dots, N-h \). These coefficients \( \alpha_q \) are used to instantiate the equation for the frequencies \( w_i \) as follows:

\[
\alpha_0 + \sum_{q=1}^{h-1} \alpha_q \cos(w_i q) = \cos(w_i h) \quad (5.8)
\]

for \( w_i, 1 \le i \le h \).

After expressing all \( \cos(iw) \) as polynomials of degree \( i \) in \( \cos(w) \), Eq. (5.8) becomes an \( h \)th degree algebraic equation in \( \cos(w) \) for the non-multiple frequencies [12]:

\[
\alpha'_0 + \alpha'_1 \cos(w) + \alpha'_2 \cos^2(w) + \dots + \alpha'_h \cos^h(w) = 0 \quad (5.9)
\]

where: the new coefficients \( \alpha'_q \) result from Eq. (5.8) as functions of the coefficients \( \alpha_q, 0 \le q \le h-1 \).

Equation (5.9) is of the kind \( g(w) = 0 \) and can be solved by the Newton-Raphson method [11]. Thus, \( h \) approximate roots are found which are the frequencies \( w_i, 1 \le i \le h \), of the \( h \) harmonics. Among these calculated \( h \) roots for \( \cos(w) \), the admissible values are those that lie between \( -1 \) and \( 1 \), since \( |\cos(w)| \le 1 \), for frequencies \( 0 < w < \pi \). Solving Eq. (5.9) is of critical importance for the success of polynomial harmonic neural network modeling, since it influences the richness of the available frequency spectrum and determines the harmonics that will be available for further study.

### 5.3.2 Isolation of significant harmonics

Among all harmonics with non-multiple frequencies only those harmonics which are the most statistically significant for describing the time series should be considered. The significant harmonics can be identified by drawing periodograms with plots of the intensity function [13]:

\[
I(w_i) = \frac{N(A_i^2 + B_i^2)}{4\pi} \quad (5.10)
\]

where: \( A_i \) and \( B_i \) are the coefficients of the \( i \)th harmonic with frequency \( w_i \).

### 5.3.3 Computing of the harmonics

In the case of non-multiple frequencies, the trigonometric models \( T(t) \) (Eq. 5.6) are linear in the coefficients and are sums of harmonics, that is, these are linear models of the kind \( Tc = y \). The amplitudes \( c = (b_0, A_1, B_1, A_2, B_2, \dots, A_h, B_h) \) are found by solving the normal equations: \( c = (T^T T)^{-1} T^T y \). After that, the amplitudes \( C_i \) and phases \( \varphi_i \) are computed from the formulae:

\[
C_i = \sqrt{A_i^2 + B_i^2} \quad \text{and} \quad \varphi_i = \arctan(B_i / A_i) \quad (5.11)
\]

where \( i \) denotes the concrete harmonic number.

The Mackey-Glass series problem is successfully solved using polynomial harmonic GMDH learning networks by Nikolaev and Iba [9, 14].

## Appendix A. Derivation of the trigonometric equations

### A.1 System of equations for the weighting coefficients

Equation (5.7) is derived using the trigonometric function \( T(t) \) (Eq. 5.6). The function values, \( y_{t+q} \), from the given time series at arbitrary points \( t+q \), equally spaced from a fixed point \( t \), can be expressed as follows:

\[
\begin{aligned}
y_{t+q} &= \sum_{i=1}^{h} [A_i \sin(w_i t + w_i q) + B_i \cos(w_i t + w_i q)] \\
&= \sum_{i=1}^{h} [A_i (\sin(w_i t)\cos(w_i q) + \cos(w_i t)\sin(w_i q)) \\
&\quad + B_i (\cos(w_i t)\cos(w_i q) - \sin(w_i t)\sin(w_i q))] \\
&= \sum_{i=1}^{h} [\cos(w_i q)(A_i \sin(w_i t) + B_i \cos(w_i t)) \\
&\quad + \sin(w_i q)(A_i \cos(w_i t) - B_i \sin(w_i t))] \quad (A.1)
\end{aligned}
\]

where: \( H_i(w_i t) = [A_i \sin(w_i t) + B_i \cos(w_i t)] \) denotes one harmonic \( i, 1 \le i \le h \). In an analogous way:

\[
y_{t-q} = \sum_{i=1}^{h} [\cos(w_i q) H_i(w_i t) - \sin(w_i q)(A_i \cos(w_i t) - B_i \sin(w_i t))] \quad (A.2)
\]

Summing equations (A.1) and (A.2) one gets:

\[
y_{t+q} + y_{t-q} = 2 \sum_{i=1}^{h} \cos(w_i q) H_i(w_i t) \quad (A.3)
\]

where: \( t \) is a fixed point from the series and \( q = 0, 1, \dots, h-1 \) are arbitrary points from the same series.

Multiplying Eq. (A.3) by weight coefficients \( \alpha_q \) and performing the summation over \( q = 0, 1, \dots, h-1 \) of the terms \( \alpha_q(y_{t+q} + y_{t-q}) \) yields Eq. (5.7):

\[
\begin{aligned}
\sum_{q=0}^{h-1} \alpha_q(y_{t+q} + y_{t-q})
&= \sum_{q=0}^{h-1} \alpha_q \left( 2 \sum_{i=1}^{h} \cos(w_i q) H_i(w_i t) \right) \\
&= 2 \sum_{i=1}^{h} H_i(w_i t) \left( \alpha_0 + \sum_{q=1}^{h-1} \alpha_q \cos(w_i q) \right) \\
&= y_{t+h} + y_{t-h} \quad (A.4)
\end{aligned}
\]

The rationale for using Eq. (5.8) in Eq. (A.4) relies on the following reasoning. Let us form all \( h \) equations for \( w_i, 1 \le i \le h \), like Eq. (5.8) of \( h \) unknowns each: \( \alpha_0 + \alpha_1 \cos(w_i) + \alpha_2 \cos(2w_i) + \cdots + \alpha_{h-1} \cos((h-1)w_i) \). Then, the cosine terms with the frequencies may be considered an \( h \times h \) matrix **G**. This matrix is *consistent*, and the matrix equation \( G\alpha = z \), where \( \alpha \) is the \( h \times 1 \) column coefficients vector, can be solved for \( w_i \), as it does not matter what is on the right-hand side for \( z \). Then, an appropriate choice for simplifying Eq. (A.4) using Eq. (A.3) is exactly \( \cos(hw_i) \), as it leads to \( \alpha_0 + \alpha_1 \cos(w_i) + \cdots + \alpha_{h-1} \cos((h-1)w_i) = \cos(hw_i) \).
