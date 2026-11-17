# 3.2 Alphabets, strings and languages

# 3.2.1 Alphabets

An alphabet \(\Sigma\) is a finite non-empty set of symbols called *letters*. It should be noted that even if elementary examples are typically given on alphabets of size 2, the practical issues addressed by grammatical inference in fields like computational linguistics involve alphabets that can be huge, and in many cases of unknown and unbounded size.

# 3.2.2 Strings

A *string* \(x\) over \(\Sigma\) is a finite sequence \(x = a_1 \cdots a_n\) of letters. Let \(|x|\) denote the length of \(x\). In this case we have \(|x| = n\).

The *empty string* is denoted by \(\lambda\) (in certain books the notation \(\epsilon\) is used for the empty string).

Alternatively a string \(x\) of length \(n\) can be used as a mapping \(x : [n] \to \Sigma\): If \(x = a_1 \cdots a_n\) we have \(x(i) = a_i, \forall i \in [n]\).

Given \(x \in \Sigma\), and \(x\) a string over \(\Sigma\), \(|x|_a\) denotes the number of occurrences of the letter \(a\) in \(x\).

Given two strings \(u\) and \(v\) we will denote by \(u \cdot v\) the concatenation of strings \(u\) and \(v\): \(u \cdot v : [|u|+|v|] \to \Sigma\) with \(\forall i \in [|u|], (u \cdot v)(i) = u(i)\) and \(\forall i \in [|v|], (u \cdot v)(|u|+i) = v(i)\). When the context allows it \(u \cdot v\) shall be simply written \(uv\).

We write \(u^R = u(n) \cdots u(1)\) for the *reversal* of \(u\).

Let \(\Sigma^+\) be the set of all finite strings over alphabet \(\Sigma\). We also define:

```
\Sigma^+ = \{x \in \Sigma^* : |x| > 0\}
\Sigma^{\le n} = \{x \in \Sigma^* : |x| \le n\}
\Sigma^{\le n} = \{x \in \Sigma^* : |x| \le n\}
```

Given a string \(x\), \(u\) is a *substring* (or a *factor*) of \(x\) if there are two strings \(l\) and \(r\) such that \(x = lur\). In that case we will also say that \(x\) is a *superstring* of \(u\).

We can count the number of occurrences of a given string \(u\) as a substring of a string \(x\) and denote this value by \(|x|_u = |\{ \in \Sigma^* : \exists r \in \Sigma^* \wedge x = lur \}|\).

\(u\) is a *subsequence* of \(x\) if \(x_{|def}\) can be obtained from \(x\) by erasing letters from \(x\).

Alternatively: \(\forall x, y, z, x_1, x_2 \in \Sigma^*, \forall a \in \Sigma\):

+   - \(x\) is a subsequence of \(x\),
+   - \(x_1 x_2\) is a subsequence of \(x_1 a x_2\),
+   - If \(x\) is a subsequence of \(y\) and \(y\) is a subsequence of \(z\) then \(x\) is a subsequence of \(z\).

Example 3.2.1 Consider \(x = abbababa\); then abb is a prefix of \(x\), and aba is a suffix of \(x\). Both are substrings of \(x\) and so is bab. bbbb is a subsequence of \(x\), but not a substring.