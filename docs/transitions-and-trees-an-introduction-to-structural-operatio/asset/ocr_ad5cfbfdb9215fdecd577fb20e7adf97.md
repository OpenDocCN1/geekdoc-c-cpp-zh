[CALL-R-RECV_BSS]
\(\frac{env_v'[x \mapsto l][next \mapsto l'], env_v'p \vdash \langle S, sto \rangle \to sto'}{env_v, env_p \vdash \langle call \, p(y), sto \rangle \to sto'}\)
where \(env_p = (S, x, env_v', env_v'p), env_v \, y = l\)
and \(l' = env_v \, next\)
and \(env_v'p = env_v \, p[+\mapsto (S, x, env_v', env_v'p)]\)

Table 7.3 Revised transition rule for procedure calls that allow recursive calls

# 7.4 Call-by-value

Another well-known parameter mechanism is call-by-value. Here, the syntax of Bump becomes

```
S ::= x := a | skip | S_1; S_2 | if b then S_1 else S_2 |
    while b do S | begin D_V D_P S end | call p(a)
D_V ::= var x := a; D_V | \epsilon
D_P ::= proc p(x) is S; D_P | \epsilon
```

The actual parameter is now an arithmetic expression a. The formal parameter x is then considered a local variable in the body of the procedure, and in a procedure call call p(a), the initial value of x is the value of the actual parameter a.

Consider as an example the procedure proc p(x) is x := x + 1 and the subsequent call call p(y + 2). Here, we must first find the value of y + 2; this value then becomes the initial value of x in the execution of the body of p.

The semantics of procedure declarations is identical to that used for call-by-reference. Again, the only change to the total semantics is that the rule for procedure call is modified.

Table 7.4 contains both versions of the rule – one for which no calls of p can be recursive and another, for which all calls of p within p become recursive.

The side conditions are common to both rules. From a lookup in env_p we discover that p is bound to (S, x, env_v', env_v'p). First, we must evaluate the actual parameter a to obtain the value v. Next, we find the next available location, l. This location will then be assigned to the formal parameter x. In the location l we now place the value v. Please notice that since we here