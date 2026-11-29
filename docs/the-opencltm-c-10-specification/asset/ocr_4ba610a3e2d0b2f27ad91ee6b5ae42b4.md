| Function | Min Accuracy - ULP values [32] |
|---|---|
| log2 | <= 3 ulp |
| log10 | <= 3 ulp |
| log1p | <= 2 ulp |
| logb | 0 ulp |
| mad | Implemented either as a correctly rounded fma or as a multiply followed by an add both of which are correctly rounded |
| maxmag | 0 ulp |
| minmag | 0 ulp |
| modf | 0 ulp |
| nan | 0 ulp |
| nextafter | 0 ulp |
| pow(x, y) | <= 16 ulp |
| pown(x, y) | <= 16 ulp |
| powr(x, y) | <= 16 ulp |
| remainder | 0 ulp |
| remquo | 0 ulp |
| rint | Correctly rounded |
| rootn | <= 16 ulp |
| round | Correctly rounded |
| rsqrt | <= 2 ulp |
| sin | <= 4 ulp |
| sincos | <= 4 ulp for sine and cosine values |
| sinh | <= 4 ulp |
| sinpi | <= 4 ulp |
| sqrt | <= 3 ulp |
| tan | <= 5 ulp |
| tanh | <= 5 ulp |
| tanpi | <= 6 ulp |
| tgamma | <= 16 ulp |
| trunc | Correctly rounded |
| native_math::cos | Implementation-defined |
| native_math::divide | Implementation-defined |
| native_math::exp | Implementation-defined |
| native_math::exp2 | Implementation-defined |
| native_math::exp10 | Implementation-defined |