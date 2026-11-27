6.56 \(\checkmark\) Let \(\mathcal{B} = \{V_1, V_2, \dots, V_n\}\) be an orthogonal set of vectors in a scalar product space. Let \(W = c_1 V_1 + c_2 V_2 + \dots + c_n V_n\) where the \(c_i\) are scalars. Prove that \(||W||^2 = |c_1|^2 ||V_1||^2 + |c_2|^2 ||V_2||^2 + \dots + |c_n|^2 ||V_n||^2\)

6.57 Let \(\mathcal{V}\) be a finite-dimensional vector space that is also a scalar product space. Prove that \(\mathcal{V}\) has an orthogonal basis. [Hint: Look in Section 6.2.]

6.58 State and prove a version of the Cauchy-Schwarz theorem (Theorem 6.1 on page 310) that is valid in any scalar product space. (For the proof, see Exercise 6.14 on page 318.)

6.59 Let \(f\) and \(g\) belong to \(C(-1, 1)\). Use the result of Exercise 6.58 to prove that \(\left(\int_{-1}^1 f(x)g(x) dx\right)^2 \le \left(\int_{-1}^1 (f(x))^2 dx\right) \left(\int_{-1}^1 (g(x))^2 dx\right)\)

6.60 Use Exercise 6.59 to prove Proposition 6.2 on page 338. For your proof, use \(|f(x)|\) in place of \(f(x)\) and make an appropriate choice for \(g(x)\).

# 6.3.1 Application to Data Compression: Wavelets

Our goal in this section is to discuss a new and rapidly developing area of mathematics, the theory of orthogonal wavelets. In Section 6.3 and its exercises, we focused on the orthogonal system of functions defined by the sine and cosine functions. We begin by introducing a different orthogonal system, the non-normalized Haar functions. They are real valued functions defined for all real numbers.

The "mother" Haar function (Figure 6.13, left) is

```
\(\tilde{H}_{0,0}(x) = \begin{cases} 1, & 0 \le x < \frac{1}{2}, \\ -1, & \frac{1}{2} \le x < 1 \\ 0, & \text{all other x} \end{cases}\) (6.42)
```

In general we define

```
\(\tilde{H}_{j,k}(x) = H_{0,0}(2^k(x - 2^{-j}k)), j, k \in \mathbb{Z}\) (6.43)
```

Then \(\tilde{H}_{j,k}\) is \(\tilde{H}_{0,0}\) translated by a factor of \(2^{-j}k\), either to the left or right, depending on the sign of \(j\) (Figure 6.13, middle) and the graph of \(\tilde{H}_{0,k}\) is the graph of \(\tilde{H}_{0,0}\) either squeezed or expanded by a factor of \(2^{-k}\) parallel to the \(x\)-axis (Figure 6.13, right), depending on the sign of \(k\).

1 In Section 6.4 we present an independent discussion of the discrete wavelet transform.