
One of the purposes of the iteration output is to keep the user informed that the code is indeed working, yet as the above code is written, the user probably will not see the iteration messages as they occur. Instead, nothing will appear for a while, and then, unexpectedly, many iteration messages will appear as Stata buffers full, decides to send to the terminal the waiting output.

To force output to be displayed, use [M-5] displayflush():

```
for (n=1; !converged(b, b0); n++) {
    printf("Iteration %4.2f: diff = %12.0g\\n", n, b-b0)
    displayflush()
    b0 = b
    ... new calculation of b ...
}
```

It is only in situations like the above that use of displayflush() is necessary. In other cases, it is better to let Stata decide when output buffers should be flushed. (Ado-file programmers: you have never had to worry about this because, at the ado-level, all output is flushed as it is created. Mata, however, is designed to be fast and so printf() does not force output to be flushed until it is efficient to do so.)

## sprintf()

The difference between sprintf() and printf() is that, whereas printf() sends the resulting string to the terminal, sprintf() returns it. Since Mata displays the results of expressions that are not assigned to variables, sprintf() used by itself also displays output:

```
: sprintf("the result is %4.2f\\n", result)
the result is 5.2130a
```

The outcome is a little different from that produced by printf() because the output-the-unassigned-expression routine indents results by 2 and displays all the characters in the string (the 0a at the end is the \\n newline character). Also, the output-the-unassigned-expression routine does not honor SMCL, electing instead to display the codes:

```
: sprintf("%txt\\tthe result is {res}%4.2f", result)
{txt}the result is {res}5.213
```

The purpose of sprintf() is to create strings that will then be used with printf(), with [M-5] display(), with fput() (see [M-5] fopen()), or with some other function.

Pretend that we are creating a dynamically formatted table. One of the columns in the table contains integers, and we want to create a %fmt that is exactly the width required. That is, if the integers to appear in the table are 2, 9, and 20, we want to create a %2.0f format for the column. We assume the integers are in the column vector dof in what follows:

```
max = 0
for (i=1; i<=rows(dof); i++) {
    len = strlen(sprintf("%4.2f", dof[i]))
    if (len>max) max = len
}
fmt = sprintf("%%%d.0f", max)
```

We used sprintf() twice in the above. We first used sprintf() to produce the string representation of the integer dof[1], and we used the %2f format so that the length would be whatever was necessary, and no more. We obtained in max the maximum length. If dof contained 2, 9, and 20, by the end of our loop, max will contain 2. We finally used sprintf() to create the %#.0f format that we wanted: %2.0f.

The format string %2#f.0f in the final sprintf() is a little difficult to read. The first two percent signs amount to one real percent sign, so in the output we now have % and we are left with %f.0f. The %f is a format—it is how we are to format max—and so in the output we now have %2, and we are left with .0f. .0f is just a string, so the final output is %2.0f.

### Conformability

**printf(fmt, r1, r2, ..., rN)**

| Argument | Dimension |
|----------|-----------|
| fmt | 1 × 1 |
| r1 | 1 × 1 |
| r2 | 1 × 1 |
| ... | ... |
| rN | 1 × 1 |
| result | void |

**sprintf(fmt, r1, r2, ..., rN)**

| Argument | Dimension |
|----------|-----------|
| fmt | 1 × 1 |
| r1 | 1 × 1 |
| r2 | 1 × 1 |
| ... | ... |
| rN | 1 × 1 |
| result | 1 × 1 |

### Diagnostics

printf() and sprintf() abort with error if a %fmt is misspecified, if a numeric %fmt corresponds to a string result or a string %fmt to a numeric result, or there are too few or too many %fmts in fmt relative to the number of results specified.

### Also see

- [M-5] displayas() — Set display level
- [M-5] displayflush() — Flush terminal-output buffer
- [M-4] io — I/O functions

## [M-5] qrd() — QR decomposition

### Syntax

```
void     qrd(numeric matrix A, Q, R)
void     hqrd(numeric matrix A, H, tau, R1)
void     _hqrd(numeric matrix A, tau, R1)
numeric matrix hqrdmultq(numeric matrix H, rowvector tau, numeric matrix X, real scalar transpose)
numeric matrix hqrdmultq1t(numeric matrix H, rowvector tau, numeric matrix X)
numeric matrix hqrdq(numeric matrix H, numeric matrix tau)
numeric matrix hqrdq1(numeric matrix H, numeric matrix tau)
numeric matrix hqrdr(numeric matrix H)
numeric matrix hqrdr1(numeric matrix H)
void     qrdp(numeric matrix A, Q, R, real rowvector p)
void     hqrdp(numeric matrix A, H, tau, R1, real rowvector p)
void     _hqrdp(numeric matrix A, tau, R1, real rowvector p)
void     _hqrdp_la(numeric matrix A, tau, real rowvector p)
```

### Description

qrd(A, Q, R) calculates the QR decomposition of A: m × n, m ≥ n, returning results in Q and R.

hqrd(A, H, tau, R1) calculates the QR decomposition of A: m × n, m ≥ n, but rather than returning Q and R returns the Householder vectors in H and the scale factors tau—from which Q can be formed—and returns an upper-triangular matrix in R1; that is a submatrix of R; see Remarks below for its definition. Doing this saves calculation and memory, and other routines allow you to manipulate these matrices:

- hqrdmultq(H, tau, X, transpose) returns QX or Q′X on the basis of the Q implied by H and tau. QX is returned if transpose = 0, and Q′X is returned otherwise.
- hqrdmultq1t(H, tau, X) returns Q′X on the basis of the Q1 implied by H and tau.
- hqrdq(H, tau) returns the Q matrix implied by H and tau. This function is rarely used.
- hqrdq1(H, tau) returns the Q1 matrix implied by H and tau. This function is rarely used.
- hqrdr(H) returns the full R matrix. This function is rarely used. (It may surprise you that hqrdr() is a function of H and not R1, R1 also happens to be stored in H, and there is other useful information there, as well.)
- hqrdr1(R) returns the R1 matrix. This function is rarely used.

_hqrd(A, tau, R1) does the same thing as hqrd(A, H, tau, R1), except that it overwrites H into A and so conserves even more memory.

qrdp(A, Q, R, p) is similar to qrd(A, Q, R): it returns the QR decomposition of A in Q and R. The difference is that this routine allows for pivoting. New argument p specifies whether a column is available for pivoting and, on output, p is overwritten with a permutation vector that records the pivoting actually performed. On input, p can be specified as . (missing)—meaning all columns are available for pivoting—or p can be specified as an n x 1 column vector containing 0s and 1s, with 1 meaning the column is fixed and so may not be pivoted.

hqrdp(A, H, tau, R1, p) is a generalization of hqrd(A, H, tau, R1) just as qrdp() is a generalization of qrd().

_hqrdp(A, tau, R1, p) does the same thing as hqrdp(A, H, tau, R1, p), except that _hqrdp() overwrites H into A.

_hqrdp_la() is the interface into the [M-1] LAPACK routine that performs the QR calculation; it is used by all the above routines. Direct use of _hqrdp_la() is not recommended.

### Remarks

Remarks are presented under the following headings:

- QR decomposition
- Avoiding calculation of Q
- Pivoting
- Least-squares solutions with dropped columns

#### QR decomposition

The decomposition of square or nonsquare matrix A can be written

A = QR

where Q is an orthogonal matrix (Q'Q = I), and R is upper triangular. qrd(A, Q, R) will make this calculation :

```
: A =

   1   2
1   7   4
2   9   6
3   9   5
4   7   2
5   3   1

: Q = R = -

: qrd(A, Q, R, B)

: Ahat = Q*R

: mreldif(Ahat, A)

3.55271e-16
```

#### Avoiding calculation of Q

In fact, you probably do not want to use qrd(). Calculating the necessary ingredients for Q is not too difficult, but going from those necessary ingredients to form Q is devilish. The necessary ingredients are usually all you need, which are the Householder vectors and their scale factors, known as H and tau. For instance, one can write down a mathematical function f(H, tau, X) that will calculate QX or Q'X for some matrix X.

Also, QR decomposition is often carried out on violently nonsquare matrices A: m x n, m >> n. We can write

```
A_{m \times n} = \left[ \begin{array}{cc} Q_1 & Q_2 \\ m \times n & m \times m-n 
\end{array} \right] \left[ \begin{array}{c} R_1 \\ R_2 
\end{array} \right]_{m \times n \quad n \times n} = Q_1 R_1 + Q_2 R_2
```

R2 is zero, and thus

```
A_{m \times n} = \left[ \begin{array}{cc} Q_1 & Q_2 \\ m \times n & m \times m-n 
\end{array} \right] \left[ \begin{array}{c} R_1 \\ 0 
\end{array} \right]_{n \times n \quad m-n \times n} = Q_1 R_1_{m \times n}
```

Thus it is enough to know Q1 and R1. Rather than defining QR decomposition as

```
A = QR, Q : m x m, R : m x n (1)
```

it is better to define it as

```
A = Q1*R1 Q1 : m x n R1 : n x n (1')
```

To appreciate the savings, consider the reasonable case where m = 4,000 and n = 3:

```
A = QR, Q : 4,000 x 4,000, R : 4,000 x 3
```

versus,

```
A = Q1*R1 Q1 : 4,000 x 3 R1 : 3 x 3
```

Memory consumption is reduced from 125,094 kilobytes to 94 kilobytes, a 99.92% saving!

Combining the arguments, we need not save Q because Q1 is sufficient, we need not calculate Q1 because H and tau are sufficient, and we need not store R because R1 is sufficient.

That is what hqrd(A, H, tau, R1) does. Having used hqrd(), if you need to multiply the full Q by some matrix X, you can use hqrdmultq(). Having used hqrd(), if you need the full Q, you can use hqrdq() to obtain it, but by that point you will be making the devilish calculation you sought to avoid and so you might as well have used qrd() to begin with. If you want Q1, you can use hqrdq1(). Finally, having used hqrd(), if you need R or R1, you can use hqrdr() and hqrdr1().
