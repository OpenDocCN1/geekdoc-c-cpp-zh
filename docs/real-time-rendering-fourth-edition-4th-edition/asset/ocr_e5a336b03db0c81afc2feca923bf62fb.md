The following collection of rules are simple to derive from the definitions:

# Conjugate rules:

(q*)* = q,

(q + r)* = q* + r*,

(qr)* = r* q*.

# Norm rules:

n(q*) = n(q),

n(qr) = n(q)n(r).

# Laws of Multiplication:

Linearity:

p(sq + tr) = spq + tpr,

(sp + tq)r = spr + tqr.

# Associativity:

p(qr) = (pq)r.

A unit quaternion, q = (qv, qw), is such that n(q) = 1. From this it follows that q may be written as

q̂ = (sin φ uq, cos φ) = sin φ uq + cos φ,

for some three-dimensional vector uq, such that ||uq|| = 1, because

n(q̂) = n(sin φ uq, cos φ) = √sin²φ (uq · uq) + cos²φ
= √sin²φ + cos²φ = 1

if and only if uq · uq = 1 ||uq||². As will be seen in the next section, unit quaternions are perfectly suited for creating rotations and orientations in a most efficient way. But before that, some extra operations will be introduced for unit quaternions.

For complex numbers, a two-dimensional unit vector can be written as cos φ + i sin φ = e^(i φ). The equivalent for quaternions is

q̂ = sin φ uq + cos φ = e^(φ uq).

The log and the power functions for unit quaternions follow from Equation 4.41:

# Logarithm: log(q̂) = log(e^(φ uq)) = φ uq,

# Power: q̂^t = (sin φ uq + cos φ)^t = e^(t φ uq) = sin(φ t) uq + cos(φ t).