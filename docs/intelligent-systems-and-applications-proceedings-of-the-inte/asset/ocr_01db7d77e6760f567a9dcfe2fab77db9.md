$r_j = a_j \mod k$

Step 2: Calculate the difference value $d_j$ between the remainder $r_j$ and the secret message $RC_j$ by

$d_j = RC_j - b_j.$

Obtain the new difference value $d'_j$ by,

\(d'_j = \begin{cases} d_j, & \text{if } -\lfloor \frac{k-1}{2} \rfloor \le d_j \le \lfloor \frac{k-1}{2} \rfloor \\ d_j + k, & \text{if } -k+1 \le d_j \le \dots \\ d_j - k, & \text{if } \lceil \frac{k-1}{2} \rceil < d_j < k \end{cases}\)

to reduce the difference among coefficients.

Step 3: The stego coefficient is obtained using

$a'_j = a_j + d'_j.$

Step 4: $RV'_1$ and $RV'_2$ are embedded into $b_1$ and $b_2$, respectively, using LSB Matching. $RV'_1$ is embedded into $b_1$ and $RV'_2$ embedded into $b_2$. The embedding process can be represented as a binary tree as shown in Fig. 6. If the LSB of $b_1$ equals $RV'_1$, following the left branch, we use formula (6) to compute $F(b_1, b_2)$ and check whether $F(b_1, b_2)$ equals $RV'_2$. We set $b'_1 = b_1$ and $b'_2 = b_2$ if they are equal, otherwise, we set $b'_1 = b_1$ and set either $b'_2 = b_2 + 1$ or $b'_2 = b_2 - 1$. If the LSB of $b_1$ is not equal to $RV'_1$, following the right branch, we use formula (6) to compute $F(b_1 - 1, b_2)$ and check whether $F(b_1 - 1, b_2)$ equals $RV'_2$. We set $b'_1 = b_1 - 1$ and $b'_2 = b_2$ if they are equal, otherwise, we set $b'_1 = b_1 + 1$ and $b'_2 = b_2$.

Step 5: Repeat Step 1 to Step 4 until all the secret messages are embedded into the coefficients. The coefficients are then transformed back to an image in the spatial domain by using Inversion Integer Wavelet Transform.

In the following, we present an illustrative example of the embedding process. Given an example in Fig. 7(a), we may obtain the coefficients through IWT, as depicted in Fig. 7(b). The secret messages to be embedded are (4,1), (2,1), (3,0), (2,1), (2,0), (2,1), (1,0) and (2,1).

The coefficients $a_1 = 163, a_2 = 159, b_1 = 0$ and $b_2 = 1$ are in the first chunk. $RC_1 = 4$ and $RC_2 = 2$ are embedded into $a_1$ and $a_2$ through MF. The $RV'_1$ is and $RV'_2 = 1$ are embedded into $b_1$ and $b_2$ by LSB Matching. First, we calculate remainders $r_1 = 163 \mod 5 = 3$ and $r_2 = 159 \mod 5 = 4$ using formula (7). The difference values $d_1 = RC_1 - r_1 = 1$ and $d_2 = RC_2 - r_2 = -2$ are obtained using formula (8). In order to reduce the difference among pixels, we compute new difference values $d'_1 = d_1 = 1$