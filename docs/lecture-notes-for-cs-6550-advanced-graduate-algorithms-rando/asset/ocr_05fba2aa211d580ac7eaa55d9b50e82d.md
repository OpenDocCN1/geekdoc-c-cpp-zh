# Fermat's little Theorem: For prime p, for all a where a!=0 mod p (i.e., a&p are relatively prime)
a^(P-1) = 1 mod P

Proof: Fix prime p & a where a!=0 mod p.

Let S = {1, ..., p-1}.

Define S' = aS mod p = {a mod p, 2a mod p, ..., (p-1)a mod p}

Claim: S = S'

Proof: For i != j where 1 <= i, j <= p-1
Suppose ai = aj mod p
Since p is prime & gcd(a, p) = 1 Then a^-1 mod p exists.
Thus, i = j mod p which is a contradiction.
-Therefore, we know S' has p-1 distinct elements
Moreover, if ai = 0 mod p then i = 0 mod p.
Thus, S' has p-1 distinct elements in {1, ..., p-1}.

Since S = S', then Pi i = Pi j mod p
(1)(2)...(p-1) = (a)(1)(a)(2)...(a)(p-1) mod p
(p-1)! = a^(p-1)(p-1)! mod p

Note, (p-1)!^-1 mod p exists, 1 = a^(p-1) mod p.
Since gcd(i, p) = 1 for all 1 <= i <= p-1