+   * always represent number in normalized form whenever possible; in such cases, $b_0 = 1$ and $b_0$ need not be stored explicitly as part of significand
+   * bit patterns with reserved exponent values (i.e., exponent values that lie outside the range $E_{min} \le E \le E_{max}$) used to represent $\pm 0, \pm \infty$, denormalized numbers, and NaNs
+   * each of (basic) formats consist of three fields:
+       * a sign bit, s
+       * a biased exponent, $e = E + \text{bias}$
+       * a fraction, $f = .b_1 b_2 \cdots b_{p-1}$
+   * only difference between formats is size of biased exponent and fraction fields
+   * value represented by basic format number related to its sign, exponent, and fraction field, but relationship is complicated by the presence of zeros, infinities, and NaNs
+   * “strange” combination of biased and sign-magnitude formats used to encode floating-point value chosen so that nonnegative floating-point values ordered in same way as integers, allowing integer comparison to compare floating-point numbers