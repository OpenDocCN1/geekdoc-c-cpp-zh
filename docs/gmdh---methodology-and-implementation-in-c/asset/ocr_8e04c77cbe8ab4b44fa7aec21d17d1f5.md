# A.2 Algebraic equation for the frequencies

The reduction of all multipliciated frequencies in Eq. (5.8) from cos(iw), 1 <= i <= h, to cos(w) is done successively according to the recursive formula:

cos(iw) = 2cos((i-1)w)cos(w) - cos((i-2)w) (A.5)

which is produced as follows:

cos(iw) = cos((i-1)w + w)
= cos((i-1)w)cos(w) - sin((i-1)w)sin(w) (A.6)
cos((i-2)w) = cos((i-1)w - w)
= cos((i-1)w)cos(w) + sin((i-1)w)sin(w)

After summation of cos(iw) and cos((i-2)w) we obtain,

cos(iw) + cos(i-2) = 2cos((i-1)w)cos(w) (A.7)

which is easily transformed into Eq. (A.5). Using formula (A.5) to reduce all frequencies cos(iw) in Eq. (5.8) to cos(w), one arrives at an hth degree algebraic equation for the non-multiple frequencies presented by Eq. (5.9): alpha_0 + alpha_1 cos(w) + alpha_2 cos^2(w) + ... + alpha_h cos^h(w) = 0.

# A.3 The normal trigonometric equation

In order to find the harmonic amplitudes A_i and B_i, 1 <= i <= h; assuming that they form a vector: c = b_0, A_1, B_1, A_2, B_2, ..., A_h, B_h; one has to solve the normal trigonometric equation c = (T^T)^-1 T^T Y using the matrix:

| 1 | sin(w1x1) | cos(w1x1) | sin(w1x1) | cos(w1x1) | ... | sin(w1x1) | cos(w1x1) |
|---|---|---|---|---|---|---|---|
| 1 | sin(w1x2) | cos(w1x2) | sin(w2x2) | cos(w2x2) | ... | sin(wp x2) | cos(wp x2) |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 1 | sin(w1xN) | cos(w1xN) | sin(w2xN) | cos(w2xN) | ... | sin(wp xN) | cos(wp xN) |