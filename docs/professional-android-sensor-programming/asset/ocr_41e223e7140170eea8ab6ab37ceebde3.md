orientation. Unfortunately, if the gyro doesn't read perfectly zero when stationary (and it doesn't), this offset and drift will keep adding to the computed angle, and within a second or so, a completely unphysical answer may be produced.

![](bbox=[0.07, 0.17, 0.95, 0.41])

FIGURE 6-6: Quick and dirty use of a low-pass filter to determine orientation

![](bbox=[0.07, 0.46, 0.95, 0.7])

FIGURE 6-7: Integrating gyroscope readings to determine orientation

# Simple Sensor Fusion: The Balance Filter

A simple sensor fusion algorithm called a balance filter or complementary filter (though it is not a complementary filter in the technical sense) has been promoted by Shane Colton at MIT (see Figure 6-8). This integrates the gyroscope to get angle, then high-pass filters the result to remove drift, and adds it to the smoothed accelerometer and compass results. The integrated, high-pass-filtered gyro data and the accelerometer/compass data are added in such a way that the two parts add to one, so that the output is an accurate estimate in units that make sense.

For the balance filter, the time constant may be tweaked to tune the response. The shorter the time constant, the better the response but the more acceleration noise will be allowed to pass through.