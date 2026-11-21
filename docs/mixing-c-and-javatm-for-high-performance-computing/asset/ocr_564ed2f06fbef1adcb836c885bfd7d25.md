# Listing 2-2. Java FFT Kernel

```
public void fft(double[] x, double[] y) {
    // Bit-reverse
    int j = 0;
    int n2 = n/2;
    for (int i=1; i < n - 1; i++) {
        int n1 = n2;
        while ( j >= n1 ) {
            j = j - n1;
            n1 = n1/2;
        }
        j = j + n1;

        if (i < j) {
            double t1 = x[i];
            x[i] = x[j];
            x[j] = t1;
            t1 = y[i];
            y[i] = y[j];
            y[j] = t1;
        }
    }
}

// Butterflies
int n1 = 0;
int n2 = 1;

for (int i=0; i < m; i++) {
    n1 = n2;
    n2 = n2 + n2;
    int a = 0;

    for (int j=0; j < n1; j++) {
        final double c = cos[a];
        final double s = sin[a];
        a += 1 << (m-i-1);

        for (int k=j; k < n; k+=n2) {
            final double t1 = c*x[k+n1] - s*y[k+n1];
            final double t2 = s*x[k+n1] + c*y[k+n1];
            x[k+n1] = x[k] - t1;
            y[k+n1] = y[k] - t2;
            x[k] = x[k] + t1;
            y[k] = y[k] + t2;
        }
    }
}
}
```

# 2.7 Bit Twiddling

The previous two sections presented quantitative comparisons of Java and C on pure-compute algorithms working from memory. This section looks at bit-twiddling in Java and C without explicit use of low-level bit-set and bit-clearing machine instructions. This means using And,