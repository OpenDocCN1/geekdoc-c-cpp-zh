Various arithmetic operations over points that are necessary to understand the ECC algorithm in detail are discussed below with relevant examples.

# 9.3.1 Adding Points in Elliptic Curves over Z_p

Addition operations on an elliptic curve can be divided into three cases:

+   1. Adding two distinct points P and Q, when P ≠ Q: If P = (x_p, y_p) and Q = (x_Q, y_Q), then R = P + Q can be determined utilizing the following rules:

```
x_R ≡ (S^2 - x_P - x_Q) mod p, and      (9.6)
y_R ≡ -y_P + S(x_P - x_R) mod p         (9.7)
```

where S ≡ (y_p - y_Q) (x_p - x_Q)^-1 mod p. Let us assume that P = (1, 5) and Q = (9, 18) are the points of Figure 9.2 we would like to add. Then,

```
s = (5 - 18) / (1 - 9) mod 23
= -13 / -8 mod 23
= 13 / 8 mod 23
= 16
```

Now, utilizing the value of s, we can have x_R and y_R as follows:

```
x_R = (16^2 - 1 - 9) mod 23
= 246 mod 23
= 16
y_R = (-5 + 16(1-16)) mod 23
= -245 mod 23
= 8
```

Hence, R = (16, 8). The necessary algorithms to understand the addition of two distinct points over an elliptic curve are given