![](bbox=[0.3, 0.07, 0.91, 0.22])

FIGURE 19.17 [a] A butterfly network that represents the fundamental computation of Fig. 19.16. [b] Pseudocode to implement [a].

FIGURE 19.18 Pseudocode to implement a decimation-in-frequency FFT. Note that the pseudocode is composed of two parts: [a] the FFT itself and [b] a bit-reversal routine to unscramble the order of the resulting Fourier coefficients.

```
(a)
m = LOG(N)/LOG(2)
N2 = N
DOFOR k = 1, m
    N1 = N2
    N2 = N2/2
    angle = 0
    arg = 2pi/N1
    DOFOR j = 0, N2 - 1
        c = cos(angle)
        s = -sin(angle)
        DOFOR i = j, N - 1, N1
            kk = i + N2
            xt = x(i) - x(kk)
            x(i) = x(i) + x(kk)
            yt = y(i) - y(kk)
            y(i) = y(i) + y(kk)
            x(kk) = xt * c - yt * s
            y(kk) = yt * c + xt * s
        END DO
        angle = (j + 1) * arg
    END DO
END DO
```

```
(b)
j = 0
DOFOR i = 0, N - 2
    IF (i < j) THEN
        xt = xi
        xj = xi
        xi = xt
        yt = yj
        yj = yi
        yi = yt
    END IF
    k = N/2
    DO
        IF (k >= j + 1) EXIT
        j = j - k
        k = k/2
    END DO
    j = j + k
END DO
DOFOR i = 0, N - 1
    x(i) = x(i)/N
    y(i) = y(i)/N
END DO
```

Pseudocode for the FFT is listed in Fig. 19.18. The first part consists essentially of three nested loops to implement the computation embodied in Fig. 19.16. Note that the real-valued data is originally stored in the array x. Also note that the outer loop steps through the M stages [recall Eq. (19.31)] of the flow graph.

After this first part is executed, the DFT will have been computed but in a scrambled order (see the right-hand side of Fig. 19.16). These Fourier coefficients can be unscrambled