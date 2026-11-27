# 9.3.5 Summary of FFT Algorithm

Fast Fourier Transform (FFT) [52] is an algorithm commonly used in mathematical and quant finance applications where a function is converted from an original domain to a representation in the frequency domain [33]. FFT will be of direct relevance to us when using transform techniques to price options as it allows us to evaluate the outer integral much more efficiently when we are evaluating multiple strikes.

If we use quadrature to approximate the remaining outer integral as detailed above, N operations are required per option. This means N^2 operations will be required to price N options with different strikes. If we leverage the power of FFT, we are able to accomplish this in N log N total operations, or log N operations per strike. This is clearly a significant speedup at N increases.

FFT, however, requires these same N log N operations to price a single strike. In the single strike case, quadrature would only require N operations, conversely making it more efficient than FFT in this situation. FFT achieves this impressive level of efficiency by using a divide and conquer approach and exploiting the periodicity of the Fourier transform when evaluating the option price for multiple strikes. The inner workings of the FFT algorithm are beyond the scope of this book, however, interested readers should consult [52] or [199].

Instead, we take the algorithm as given and focus on aligning our problem so that it is suitable for pre-built FFT algorithms. If we are able to do this, then we can take advantage of the superior efficiency of FFT algorithms to obtain prices for entire volatility surfaces with high accuracy. FFT algorithms allow us to solve problems of the following form:

\(\omega(m) = \sum_{j=1}^N e^{-i \frac{2\pi}{N}(j-1)(m-1)} x(j)\) (9.58)

where m = 1 ... N.

In the next section, we show how we are able to reformulate our outer pricing integral in the form of (9.58) enabling us to benefit from the increased efficiency of the underlying FFT algorithm.

# 9.3.6 Calculating Outer Pricing Integral via FFT

As we saw in the last section, the FFT algorithm developed by Cooley and Tukey can solve problems in the form of (9.58). Further, remember that the remaining integral that we needed to solve is of the form of (9.36). If we then apply the trapezoidal rule to (9.36), as we did on (9.53) we are left with:

\(C_T(k_m) \approx \frac{e^{-\alpha k_m}}{\pi} \sum_{j=1}^N \frac{\Delta v}{2} \left[ e^{-iv_j k_m} \Psi(v_j) + e^{-iv_{j+k_m}} \Psi(v_{j+1}) \right]\)
\(\approx \frac{e^{-\alpha k_m}}{\pi} \frac{\Delta v}{2} \left[ F(v_1) + 2F(v_2) .. 2F(v_N) + F(v_{N+1}) \right]\)