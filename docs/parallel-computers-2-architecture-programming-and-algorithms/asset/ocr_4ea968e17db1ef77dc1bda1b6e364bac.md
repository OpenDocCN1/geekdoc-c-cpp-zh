action of a switch can be defined by including the switching function as a comment between parentheses (see rule (17) below). For example:

```
nE x ( ( x / 2^k ) 2^k + ||x||_2 + 2^{k-1} ||_k, k = 1, ..., log_2 n ) x mM
```

represents the exchange permutation considered in §3.3.2 and shown in figure 3.9. In the above expression ⌊f⌋ is the integer floor function of f, and ||x||_2 means that the argument x is taken modulo 2^k (see §3.3). Alternatively, substitution may be used to achieve greater clarity, e.g.

```
nE x H3 x mM; H3 = H(|x|_2 ...).
```

A switch may also be specified by using the unit symbol S. This is useful when the switch connection is one-sided: for example when a number of identical units are connected by a switch in a MIMD system, or when the switch is a major unit of the system which should be emphasised. For example

```
C(Cedar cluster) = 8C x S (local omega switch).
```

# C Comments

The notation is open-ended to the extent that comments may be added throughout to clarify the meaning of a unit or connection.

(17) Comments are enclosed in parentheses ( ) and contain additional optional information about the immediately preceding symbol. The information may have any syntax, e.g.

+   M1*10(bipolar)—M2*400(mos)—M3*11ms(disc) a memory hierarchy,
+   Fp(*, ECL) a pipelined floating-point multiplier in ECL technology,
+   Ip(4 segs) [] a four-segment instruction pipeline.

Note the use of a comment as a superscript in order to allow nonstandard time units. The unspecified unit symbol (U) allows any unit to be defined, e.g.

U(2803) an IBM 2803 control unit.

In the case of data connections the parentheses are inserted between a pair of dashes or crosses, e.g.

```
E—(half mile coaxial line)—M; E x (Banyan network) x M.
```

The following symbols are used: bit is denoted by (b) and byte (B), with the usual su unit prefixes and the convention K = 1024, M = K^2, G = K^3, T = K^4.

# D Control of units

A set of units under the control of an instruction stream defines a computer.