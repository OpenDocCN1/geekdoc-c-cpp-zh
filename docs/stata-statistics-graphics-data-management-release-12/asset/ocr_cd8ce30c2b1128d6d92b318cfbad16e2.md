Also see ftperiodogram(), below.

fttime(r, s) retimes the signal s to be on the same time scale as convolve(r, s). This is useful in graphing and listing results but is otherwise not required. ftime() uses only the length of r, and not its contents, to perform the retiming. If the response vector is of length 2k + 1, a vector containing k zeros, s, and k more zeros is returned. Thus the result of ftime(r, s) is p-conformable with convolve(r, s).

ftfreq(H, delta) returns a p-conformable-with-H vector containing the frequencies associated with the elements of H. delta is the sampling interval and is often specified as 1.

ftperiodogram(H) returns a real vector of length n/2 containing the one-sided periodogram of H (length n), calculated as

|H(f)|^2 + |H(-f)|^2

excluding frequency 0. Thus ftperiodogram(H) [1] corresponds to frequency 1 (-1, ftperiodogram(H) [2] to frequency 2 (-2), and so on.

# Warnings

invfft(H) will cast the result down to real if possible. Code C(invfft(H)) if you want to be assured of the result being stored as complex.

convolve(r, s) is not the same as convolve(s, r).

convolve(r, s) will cast the result down to real if possible. Code C(convolve(r, s)) if you want to be assured of the result being stored as complex.

For convolve(r, s), the response function r must have odd length.

# Conformability

+   fft(H):
+     h: 1 x n or n x 1, n a power of 2
+     result: 1 x n or n x 1
+   
+   invfft(H):
+     H: 1 x n or n x 1, n a power of 2
+     result: 1 x n or n x 1
+   
+   _fft(h):
+     h: 1 x n or n x 1, n a power of 2
+     result: void
+   
+   _invfft(H):
+     H: 1 x n or n x 1, n a power of 2
+     result: void
+   
+   convolve(r, s):
+     r: 1 x n or n x 1, n > 0, n odd
+     s: 1 x 2k + 1 or 2k + 1 x 1, i.e., s of odd length
+     result: 1 x 2k + n or 2k + n x 1