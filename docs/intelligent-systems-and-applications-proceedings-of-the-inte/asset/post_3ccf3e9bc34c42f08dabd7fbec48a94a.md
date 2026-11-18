

## 3 The Proposed Scheme

Encoding the message before doing the knapsack encryption [12] can resist low-weight attack and low-density attack because it can realize a high density above 1 and high pseudo-density above 1. The proposed scheme is based on the multiple knapsacks with plaintext encoding. It uses two non-superincreasing sequences and one superincreasing sequence to enhance the security of knapsack. In our scheme there are three phases: the key generation phase, the encryption phase and the decryption phase, respectively.

### 3.1 Key Generation Phase

| Private key | Public key |
|---|---|
| A, B, E, p, v, σ, w, G⁻¹ | G, F, K, H, u, n |

Bob generates the n×n matrix G, G is used to encode the plaintext.

- (1). Decide the dimensions $n$ and $u$ such that $n > u$.
- (2). Generate the encoding matrix $G$.

$$G = [\vec{s_1} | \vec{s_2} | \vec{s_3} | \cdots | \vec{s_n}] = \begin{bmatrix} g_0 & g_1 & g_2 & \cdots & g_{n-1} \\ g_{n-1} & g_0 & g_1 & \cdots & g_{n-2} \\ g_{n-2} & g_{n-1} & g_0 & \cdots & g_{n-3} \\ \vdots & \vdots & \vdots & & \vdots \\ g_{u+1} & g_{u+2} & g_{u+3} & \cdots & g_u \\ g_{u+1} & g_{u+2} & g_{u+3} & \cdots & g_u \end{bmatrix}$$ (1)

Let $\vec{\xi_1}, \vec{\xi_2}, \vec{\xi_3}, \cdots, \vec{\xi_n} \in \{0, 1\}^n$ be column vectors such that $\det(\hat{G}) \neq 0$ over Galois Field $GF(2)$ where $\hat{G} = [\vec{\xi}_{\sigma(u+1)} | \vec{\xi}_{\sigma(u+2)} | \cdots | \vec{\xi}_{\sigma(n)}]$,

$\sigma$ is a permutation of integers $(1, 2, 3, \dots, n)$. For example, if we select $\sigma = \{4, 2, 3, 1\}$, $[\vec{\xi}_{\sigma(1)} \vec{\xi}_{\sigma(2)} \vec{\xi}_{\sigma(3)} \vec{\xi}_{\sigma(4)}] = [\vec{\xi_4} \vec{\xi_2} \vec{\xi_3} \vec{\xi_1}]$.

- (3). Generate three knapsack sequences $A, B, E$

Three knapsack sequences $A = (a_1, a_2, \cdots, a_n)$, $B = (b_1, b_2, \cdots, b_n)$, $E = (e_1, e_2, \cdots, e_n)$ are chosen so as to satisfy Conditions 1, 2 and 3 below. The sequences of $A = (a_1, a_2, \cdots, a_n)$ and $B = (b_1, b_2, \cdots, b_n)$ are non-superincreasing, i.e.

- [Condition 1].
- For $k = 1, 2, \dots, n-u-1, n-u$, such that
- $a_k = random(2'), b_k = random(2'), e_i = random(2')$. (2)

- [Conditions 2].
- For $k = n-u+1, n-u+2, \dots, n$,
- \( a_k \le \sum_{i=1}^{k-1} a_i \& b_k \le \sum_{i=1}^{k-1} b_i \) (3)

The $e_i$ is generated to satisfy Conditions 3.

- [Conditions 3].
- For $k = n-u+1, \cdots, n$,

$$ e_k > -a_l b_l + \left( \sum_{i=l}^{k-1} a_i \right) \left( \sum_{i=l}^{k-1} b_i \right) + \sum_{i=l}^{k-1} e_i - a_{n-w+1} (2^{n-1} - 2^{l-1}) \left( a_l - \sum_{i=l}^{k-1} a_i \right) - b_{n-w+1} (2^{n-1} - 2^{l-1}) \left( b_l - \sum_{i=l}^{k-1} b_i \right) $$ (4)

- (4). Choose positive integers p, w and v, so as to satisfy that

$$ p > \left( \sum_{i=l}^{n} a_i \right) \left( \sum_{i=l}^{k-1} b_i \right) + \sum_{i=l}^{n} e_i $$ (5)

$$ \text{gcd}(w, p) = \text{gcd}(v, p) = 1 $$ (6)

- (5). Generate the F, K, H sequences

We can get the public keys based on the secret key {A, B, E, p, w, v} and calculate three sequences F, K, H, such that

- For i=1, 2, ..., n

$$ f'_i \equiv w a_i \, (\text{mod } p), \, k'_i \equiv v b_i \, (\text{mod } p), \, h'_i \equiv w v e_i \, (\text{mod } p) $$ (7)

Then the \(\sigma\) is used to permute

$$ f_{\sigma(i)} = f'_i, \, k_{\sigma(i)} = k'_i, \, h_{\sigma(i)} = h'_i $$ (8)

Then

$$ F = (f_1, f_2, \cdots, f_n), \, K = (k_1, k_2, \cdots, k_n), \, H = (h_1, h_2, \cdots, h_n) $$ (9)

### 3.2 Encryption Phase

Fig. 1 shows how the encryption phase works. Alice encrypts the plaintext message \( M \in \{0, 1\}^n \) into the ciphertext C as follows.

- (1) Alice obtains Bob's public key {G, F, K, H}
- (2) Encoding plaintext \( M \in \{0, 1\}^n \) into \( m = (m_1, m_2, m_3, \cdots, m_n) \in \{0, 1\}^n \)

$$ m = MG (\text{mod } 2) $$ (10)

After plaintext encoding, the length of messages is extended from u to n.

![](img/207b1156b3e1975e9436d1783250becc_807_0.png)

- (3) The encoding plaintext \(m = (m_1, m_2, m_3, \cdots, m_n) \in \{0, 1\}^n\), and the ciphertext is computed by \(C = C_1 + C_2 + C_3\) where

```
\(C_1 = f_1 m_1 + f_2 m_2 + f_3 m_3 + \cdots + f_n m_n,\)
\(C_2 = k_1 m_1 + k_2 m_2 + k_3 m_3 + \cdots + k_n m_n,\)
\(C_3 = h_1 m_1 + h_2 m_2 + h_3 m_3 + \cdots + h_n m_n\)
(11)
```

### 3.3 Decryption Phase

When Bob accepts the encryption message \(C\), he can use his private key \(\{A, B, E, p, w, v, \sigma\}\) to decrypt and get the original message \(M\), the decryption is presented as follows.

- (1). Bob computes \(D(C) = w^{-1} \cdot v^{-1} C (\text{mod } p)\). The \(w^{-1}\) and \(v^{-1}\) are the modular inverse of \(w (\text{mod } p)\) and \(v (\text{mod } p)\). Then

```
\(D(C) = \left( \sum_{i=1}^n a_i m_i \right) \left( \sum_{i=1}^n b_i m_i \right) + \sum_{i=1}^n e_i m_i\)
(12)
```

- (2). The procedures of decrypting plaintext \(M = (m_1, m_2, m_3, \cdots, m_n) \in \{0, 1\}^n\) are summarized in Table 1.

### Table 1. Decryption of the proposed scheme

Input: C

Output: M = (m_1, m_2, ..., m_n) \in {0, 1}^n

- (1). For k=n down to n-u+1 do
  - (a) Set

    d = \left( \sum_{i=1}^n a_i m_i + a_k \right) \left( \sum_{i=1}^n b_i m_i + b_k \right) + \sum_{i=1}^n e_i m_i + e_k

  - (b) If D(C) \ge d then \hat{m}_k = 1, else \hat{m}_k = 0

- (2). Get the u-dimensional vector \hat{m} = (\hat{m}_1, \hat{m}_2, \hat{m}_3, \cdots, \hat{m}_u)
- (3). Compute the mod inverse matrix \hat{G}^{-1} = det(\hat{G}) \times inv(\hat{G}) (mod 2)
- (4). Obtain the message M = \hat{m}\hat{G}^{-1} (mod 2)

Because the inverse matrix of \hat{G}^{-1} exists and \hat{m} = M\hat{G}

## 4 Security and Performance Analysis

### 4.1 Security against low-density attack

In general, the density of knapsack is defined by d = n/(log_2 max a_i), when the ciphertext C is given by C = \sum_{i=1}^n a_i \alpha_i. The Low-density attack (LDA) proposed by Lagarias and Odlyzko can solve general knapsack problems when the density is less than 0.6465 [7]. Low-density attack converts the subset sum problem into the problem of finding a particular short vector v in a lattice, and then uses a lattice basis reduction algorithm. LLL algorithm proposed by A. K. Lenstra, H. W. Lenstra, Jr., and L. Lovasz is a lattice basis reduction algorithm to find short vector v [15]. The improved LDA proposed by Coster et al. can solve almost all subset sum problems when the density of the knapsack is less than 0.9408 [8].

In the proposed scheme, low-density attack does not work completely, because ciphertext C is composed by:

C = C_1 + C_2 + C_3 = \sum_{i=1}^n f_i m_i + \sum_{i=1}^n k_i m_i + \sum_{i=1}^n h_i m_i .

First, the attacker must get C_1 from C. It can be considered a difficult factoring problem, because attacker only knows the Ciphertext C and three sequences F, K and H. If attacker knows C_i after solving the factoring problem, the density of the Knapsack is given by d = n/log_2 p, when

