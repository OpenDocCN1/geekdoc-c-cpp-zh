
Various arithmetic operations over points that are necessary to understand the ECC algorithm in detail are discussed below with relevant examples.

## 9.3.1 Adding Points in Elliptic Curves over Z_p

Addition operations on an elliptic curve can be divided into three cases:

- 1. Adding two distinct points P and Q, when P ≠ Q: If P = (x_P, y_P) and Q = (x_Q, y_Q), then R = P + Q can be determined utilizing the following rules:

```
x_R ≡ (S^2 - x_P - x_Q) mod p, and      (9.6)
y_R ≡ -y_P + S(x_P - x_R) mod p         (9.7)
```

where S ≡ (y_P - y_Q) (x_P - x_Q)^-1 mod p. Let us assume that P = (1, 5) and Q = (9, 18) are the points of Figure 9.2 we would like to add. Then,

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

Hence, R = (16, 8). The necessary algorithms to understand the addition of two distinct points over an elliptic curve are given below.

### Algorithm 9.2: EGCD(a, b, &u, &v)//
Extended GCD Gives g = a*u + b*v

```
Begin
u <- 1, v <- 0, g <- a, u1 <- 0, v1 <- 1, g1 <- b
while (g1 != 0)
    q <- floor(g/g1);
    t1 <- u - q*u1;
    t2 <- v - q*v1;
    t3 <- g - q*g1;
    u <- u1
    v <- v1
    g <- g1
    u1 <- t1
    v1 <- t2
    g1 <- t3;
end while
return g
End
```

Steps for calculating the inverse modulus are given in Algorithm 9.3.

### Algorithm 9.3: InverseModulus(a, n)//Solve Linear Congruence Equation x*z = 1 (mod n) for z

```
Begin
Local Variable: u, v, g, x
x <- a % n
g <- EGCD(x, n, u, v) //describe in Algorithm 9.2
if (g != 1)
    z <- 0
else
    z <- u % n
end if
return z
End
```

Algorithm 9.4 demonstrates how to perform negative modulus operations.

### Algorithm 9.4: NegativeModulus(a, p)

```
Begin
    b <- a * -1;
    n <- ceiling((float)b/p)
    return (n * p) - b
End
```

Algorithm 9.5 illustrates the steps to add two distinct points over an elliptic curve.

### Algorithm 9.5: AddPoints(xp, yp, xq, yq, &xr, &yr, p)

```
Begin
n <- yp - yq
d <- xp - xq
if (d < 0)
    n <- n * -1;
    d <- d * -1;
end if
x <- InverseModulus(d, p) //describe in Algorithm 9.3
if (n * x > 0) s = (n * x) % p;
else s = NegativeModulus(n * x, p) //describe in Algorithm 9.4
end if
xr <- (s * s - xp - xq)
if (xr < 0) xr <- NegativeModulus(xr, p)
else xr <- xr % p
end if
yr <- (-yp + s * (xp - xr));
if (yr < 0) yr <- NegativeModulus(yr, p);
else yr = yr % p;
End
```

- 2. Adding the points P and -P: The addition of the points P and -P poses a unique situation since the line through the two points is vertical, which will never intersect the elliptic curve at any point. So, it can be defined as P + (-P) = O, the point of infinity.

- 3. Adding a point with the point at infinity: When a point is added to the point of infinity, it produces the same point, e.g., P + O = P.

## 9.3.2 Scalar Multiplication

Scalar multiplication of k × P is a repetitive addition of a point P = (xp, yp), until it reaches k, where k > 0. For instance, when k = 3, in that case, 3P = P + P + P. If yp = 0 mod p, then P = -P. In other cases, 2P = P + P = R,

```
x_R ≡ s^2 - 2x_P mod p, and
y_R ≡ -y_P + s(x_P - x_R) mod p
```

where s ≡ (3x_P^2 + a)(2y_P)^-1 mod p. Let us assume that P = (11, 10), then 2P can be calculated as

```
s = (3 x 11^2 + 1)(2 x 10)^-1 mod 23
= 364 / 20 mod 23
= 91 / 5 mod 23
= (91 x 14) mod 23
= 1274 mod 23
= 9
```

Now, utilizing the value of s, we can have x_R and y_R as follows:

```
x_R = (9^2 - 2 x 11) mod 23
= (81 - 22) mod 23
= 59 mod 23
= 13
```

y_R = -10 + 9 (11 - 13) mod 23
= (-10 - 18) mod 23
= -28 mod 23
= 18

Hence, R = 2P = (13, 18). One important point to notice here is that 2P is now a distinctive point. Consequently, R + R = 2R = 4P. To find 3P, we have to utilize Algorithm 9.5 since 2P and P are now two distinct points. Therefore, the x- and y-coordinates of 3P can be found using Equations (9.6) and (9.7). Similar procedures can be repeated to get the scalar multiplication of any k × P, where k > 0. Algorithms 9.6 and 9.7 illustrate the steps that can be followed to find the double of a point and a scalar multiplication of a point, respectively.

### Algorithm 9.6: AddDouble(xp, yp, &xr, &yr, a, p)

```
Begin
n <- 3 * xp * xp + a
d <- 2 * yp
if (d < 0)
    n <- n * -1;
    d <- d * -1;
end if
xr <- InverseModulus(d, p) //describe in Algorithm 9.3
if (n * x > 0) s = (n * x) % p;
else s = NegativeModulus(n * x, p) //describe in Algorithm 9.4
end if
xr_ <- (s * s - 2 * xp)
if (xr_ < 0) xr <- NegativeModulus(xr_, p)
else xr <- xr_ % p;
end if
yr_ <- (-yp + s * (xp - xr));
if (yr_ < 0) yr <- NegativeModulus(yr_, p);
else yr = yr_ % p;
End
```

Algorithm 9.7 demonstrates the scalar multiplication of a point to k times.

### Algorithm 9.7: Scalar Multiplication (k, xp, yp, &xr, &yr)

```
Begin
AddDouble(xp, yp, &xr, &yr, a, p)
for i <- 0 to k - 2
    xq <- xr;
    yq <- yr;
    xr <- 0;
    yr <- 0;
    AddPoints(xp, yp, xq, yq, xr, yr, p)
end for
End
```

## 9.4 Discrete Logarithm Problem

Let us consider the scalar multiplication of k × P = R, where P is a point of an elliptic curve and k < p. According to the rules of an abelian group [4], R is also going to be a point of that elliptic curve. It is relatively easy to calculate R when both k and P are known. However, it is relatively hard to discover k when R and P are known. This is known as the discrete logarithm problem for an elliptic curve. Let us assume that R = (16, 8) when P = (11, 10), and we would like to search out k utilizing the brute-force method.

- P = (11, 10)
- 2P = (13, 18)
- 3P = (15, 20)
- 4P = (9, 18)
- 5P = (19, 22)
- 6P = (1, 5)
- 7P = (17, 10)
- 8P = (18, 13)
- 9P = (20, 19)
- 10P = (16, 8)

Since 10P = (16, 8) = R, therefore the discrete logarithm in this instance is k = 10. In real applications, a large value is chosen as k to make the brute-force attack infeasible.

## 9.5 Elliptic Curve Cryptography

In the following sections, we detail the ECC techniques by separating them into three subsections according to their functionalities.

### 9.5.1 Elliptic Curve Diffie-Hellman Key Exchange

Let us assume that A and B are two parties who desire to perform a secure message exchange. The first requirement to complete this process is to generate keys that can be done utilizing the steps mentioned below:

- 1. Both parties must agree upon a large prime number p and two elliptic curve parameters a and b of Equation (9.3), which defines the elliptic group of points Ep(a, b).
- 2. Then, they have to pick a base point P on the elliptic curve Ep(a, b) over a finite field Zp.
- 3. It is also necessary to choose a large integer number between 1 and the order of the abelian group Ep(a, b), which would be considered a private key. Let us consider that A chooses m as its private key (PR_A), and B chooses n as its private key (PR_B).
- 4. A then generates a public key PU_A = m × P.
- 5. B similarly generates a public key PU_B = n × P.
- 6. After generating their relevant keys, they must exchange their public keys between each other. When A has the public key of B, it can now generate the secret key K = m × PU_B. On the other hand, B can also generate the secret key K = n × PU_A

If we keenly observe the two produced secret keys, we see that they are the same because

m × PU_B = m × (n × P) = n × (m × P) = n × PU_A

### 9.5.2 Key Exchange Example

Let us now assume that the base point P = (15, 3). A chooses its private key m = 7, and B chooses its private key n = 5. Now,

PU_A = m × P = 7 × (15, 3) = (15, 20)

PU_B = n × P = 5 × (15, 3) = (20, 19)

Then, secret key K can be found as

```
K_A = m × PU_B
= 7 × (20, 19)
= (20, 4)
K_B = n × PU_A
= 5 × (15, 20)
= (20, 4)
K_A = K_B = K
```

### 9.5.3 Elliptic Curve Encryption/Decryption

There are a lot of methods available in the literature that propose various techniques of elliptic curve encryption and decryption. In this chapter, one of the simplest techniques is chosen for those operations for a better understanding of the ECC algorithm. Let us consider that A wants to send a message to B that is also a point on the elliptic curve, M = (x_M, y_M). A must perform the following operations to encrypt the message:

```
C = M + m × PU_B
```

Then, A sends the pair (m × P, C) to B, where P is the base point. After receiving the encrypted message, B utilizes its secret key to decrypt the message as follows:

```
C + (-n) × (m × P) = C - n × (m × P)
= M + m × PU_B - n × (m × P)
= M + m × (n × P) - n × (m × P)
= M
```

### 9.5.4 Encryption/Decryption Example

Let us assume that A wants to transmit a message to B that is encoded on the elliptic point M = (19, 1). Consider the previous key exchange
