We define successive approximations to \( f \in \mathcal{F}((0, 2^{k_0})) \) by:

\( G_m(x) = h_0(f)1_{k_0} + \sum_{k=k_0}^{k_0+m-1} \sum_{j=0}^{2^k-1} h(f)_{jk} H_{jk}(x) \quad (6.52) \)

where \( h(f)_{jk} \) are as in (6.50) and

\( h_0(f) = 2^{-\frac{k_0}{2}}(f, 1_{k_0}) = 2^{\frac{k_0}{2}} \int_0^{2^{k_0}} f(x) dx \quad (6.53) \)

# EXAMPLE 6.12

Find \( h(f)_{jk} \) and \( h_0(f) \) for the function \( f \in \mathcal{F}((0, 1)) \) indicated below and graphed in Figure 6.14 where the vertical lines indicate discontinuities.

\( f(x) = \begin{cases} x, & 0 \le x < 0.5 \\ 1, & 0.5 \le x < 1 \end{cases} \)

Solution. Since \( [0, 1) = [0, 2^k) \), we need to compute \( h_0(f) \) and \( h_{jk}(f) \) for \( k \ge 0 \) and \( 0 \le j < 2^k \). Finding \( h_0(f) \) is simple:

\( h_0(f) = \int_0^1 f(x) dx = \int_0^{0.5} x dx + \int_{0.5}^1 1 dx = \frac{5}{8} \)

Case 1: \( k=0 \) Since \( 0 \le j < 2^0 \), we need only compute \( h_{0,0} \). From (6.50)

\( h_{0,0}(f) = \left( \int_0^{0.5} x dx - \int_{\frac{1}{2}}^1 1 dx \right) = -\frac{3}{8} \)

Case 2: \( k > 0 \) In this case the value of \( h(f)_{jk} \) depends on whether \( I_{jk} \subset [0, 0.5) \) or \( I_{jk} \subset [0.5, 1) \). In the latter case, from (6.48) on page 346, \( h(f)_{jk} = 0 \), and in the former case, from (6.51) on page 347, \( h(f)_{jk} = -2^{-\frac{k+1}{2}} \). This occurs for \( 0 \le j < 2^{k-1} \).

Figure 6.14 shows graphs of \( G_2 \) and \( G_7 \). (Discontinuities are indicated with vertical lines.) They look very similar to the graph of \( f \) shown on the left in Figure 6.14.

Now suppose that we want to transmit the graph of the function \( f(x) \) in Example 6.12 over the internet so that it can be displayed on a computer screen of size \( 2^{10} \times 2^{10} \) pixels. The bottom edge of the screen has \( 2^{10} \) pixels corresponding tothe values \( x_j = 2^{-10}j, 0 \le j < 2^{10} \). To send an exact copy if the graph we need to send all of the values \( y_j = f(x_j) \); hence we must send \( 2^{10} \) numbers.