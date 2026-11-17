# 5.3.1.3 Empirical Mode Decomposition

ECG signals are highly nonstationary, and use of an adaptive approach such as the empirical mode decomposition (EMD) has shown promise in reducing the effect of power line interference [14]. The EMD method was first presented by Huang et al. [63], and is an effective algorithm for time-frequency analysis of real-world signals. EMD is a fully data driven, unsupervised signal decomposition approach, and does not require any a priori-defined basis function, unlike the Fourier and wavelet-based methods which require predefined basis functions to represent a signal. The algorithm functions by decomposing the signal into finite and often small number of its intrinsic mode functions (IMF), which represents zero-mean amplitude and frequency modulated components. The Hilbert transform of intrinsic mode functions provide meaningful instantaneous frequency estimates. The EMD algorithm is as follows [14, 63]:

For a signal x(t), the first step is to identify all local maxima and minima. All the local maxima are then connected by a cubic spline curve to form an upper envelope E_u(t). A similar operation is performed on all the local minima to obtain E_l(t). Given the envelope of upper and lower envelope, the next stage is to obtain the mean, denoted as m_1(t) = 0.5 * [E_u(t) + E_l(t)]. This mean m_1(t) is subtracted from the signal x(t). Thus, the first proto-IMF h_1(t) is obtained as

h_1(t) = x(t) - m_1(t) (5.5)

The process explained above is referred to as the sifting process. Note that h_1(t) still contains multiple extremes between the zero crossings, and the sifting process is applied again to it. The process is repeated to the proto-IMF h_k(t) until the first IMF c_1(t) is obtained after satisfying a stopping criteria. The commonly used criteria is the sum of difference δ, given by

δ = Σ_{i=0}^{T} |h_{k,i} - h_k(t)|^2 / h_{k,i}^2 (5.6)

When δ is smaller than some threshold value, the first IMF c_1(t) is obtained. The next step involves computing the residual signal r_1(t), which is

r_1(t) = x(t) - c_1(t) (5.7)

The residual signal still contains vital information, and is now treated as a new signal, i.e., r_1(t) → x(t). All the operations described above for processing x(t) are applied again until the next IMF c_2(t) is obtained. This process is repeatedly performed until r_T(t) is either a constant, or a monotonic slope, or a function with only one extreme. A Hilbert transform can be applied to each of the IMFs to get a series of instantaneous frequency ω_i(t) and amplitude a_i(t), where the subscript i corresponds to the i^th IMF.

A Hilbert transform of each IMF c_i(t) is given by:

u_i(t) = (1/π) ∫_{-∞}^{+∞} c_i(τ)/(t-τ) dτ (5.8)

One can reconstruct an analytic signal z_i(t) from u_i(t) obtained in Equation 5.8 and c_i(t).

z_i(t) = c_i(t) + ju_i(t) = a_i(t)e^{jθ_i(t)} (5.9)

where,

a_i(t) = √(c_i^2(t) + u_i^2(t)), θ_i(t) = arctan(u_i(t)/c_i(t)) (5.10)

The instantaneous frequency of c_i(t) is defined as