The Kalman filter is very good at this because it can determine the presumed path and take all the complications of an irregular topology (both of the physical detector and nonlinear magnetic field) in its stride.

Figure 15-5 shows a Kalman filter-based track fitting. As more track hits are corrected, the confidence about the track is increased and the predicted precision becomes higher. This is shown in the illustration by the decreasing thicknesses of the prediction arrows. Various filtering effects are applied to arrive at the final track's trajectory positions.

![](bbox=[0.1, 0.25, 0.9, 0.48])

FIGURE 15-5: Using a Kalman filter to obtain an accurate path

# Kalman Filter Steps

Figure 15-6 shows the steps of a Kalman filter. The symbol x is the state vector of the particle at each plane (position and velocity), and C is the covariance (confidence) matrix. The other symbols represent the magnetic field and various states of the system:

+   - The initial approximation step sets an approximate value of the vector x 0 and the covariance matrix C0.
+   - The prediction step describes the deterministic changes of the vector over time to an adjacent station.
+   - The process noise step describes probabilistic deviations of the vector due to noise (qk), and so on.
+   - The final step filters the actual values Mk, Hk, and Vk, taking into account the previous three steps.

The CBM team at GSI has implemented a fast Kalman filter for use in the track-fitting stage of their high-energy particle analysis. For each track, two arrays are maintained — one for particle state (position, velocity, and momentum), and another for the covariance values used for determining trajectory confidence. The filter is applied to each track in turn at each station along its trajectory to smooth out inaccuracies and errors, and used to derive a corrected track position.