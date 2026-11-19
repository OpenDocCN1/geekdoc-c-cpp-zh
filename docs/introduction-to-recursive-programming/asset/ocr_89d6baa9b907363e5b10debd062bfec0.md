```
Listing 4.8 Recursive functions that compute the double sum in (4.3).
1 def inner_sum(n, m):
2     if n <= 0:
3         return 0
4     else:
5         return inner_sum(n - 1, m) + (m + n)
6
7 def outer_sum(m, n):
8     if m <= 0:
9         return 0
10    else:
11        return outer_sum(m - 1, n) + inner_sum(n, m)
12
```

# 4.2 BASE CONVERSION

Numbers can be represented in different ways, depending on a particular **base** or radix. Typically, we use a base-10 numeral system where a sequence of digits, say 142, represents the number \(1 \cdot 10^2 + 4 \cdot 10^1 + 2 \cdot 10^0\). In general, for a particular base \(b\), the value of a number \(x\) can be expressed as a unique sequence of \(m\) digits \(d_{m-1} \cdots d_0\), where:

\(x = \sum_{i=0}^{m-1} d_i b^i, \tag{4.4}\)

with \(0 \le d_i < b\), and \(d_{m-1} \neq 0\) (i.e., we omit writing leading zeros). Therefore, different bases lead to distinct sequences of digits that represent the same number. Regarding notation, the base can be specified through a subscript, which we usually omit when it is 10. For example, \(142_{10} = 142\), but \(142_5 = 1 \cdot 5^2 + 4 \cdot 5^1 + 2 \cdot 5^0 = 25 + 20 + 2 = 47\). In this section we will examine algorithms for converting numbers expressed in some base to another one.

# 4.2.1 Binary representation of a nonnegative integer

In this example the goal consists of developing a recursive function that, given a particular nonnegative integer \(n\) (in base 10), returns a new integer that contains the binary representation of \(n\), which is the sequence of base-2 digits (i.e., bits) associated with the value of \(n\). The output will also be a number in base 10, but its digits will only be either zero or one. Thus, we can interpret that the digits actually correspond to bits.