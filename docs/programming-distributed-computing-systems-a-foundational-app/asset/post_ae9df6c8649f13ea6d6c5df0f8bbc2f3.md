
## 3.1.1 Free And Bound Variables

It is important to understand the notion of scope of variables, since the same channel name, e.g., x, may refer to different channels if it appears in different scopes. The notion of scope of variables is very similar to the λ calculus (see section 2.2). Whereas λ was the only variable binder in the λ calculus, in the π calculus, the input prefix a(x).P and the new channel operator (νx)P both bind x in P. Conversely, the output prefix ax.P does not bind x in P.

For example, in the expression

c(x).\tilde{d}x.P,

the variable x refers to the same channel, whose name is read over channel c and subsequently written over channel d. On the other hand, in the expression

\tilde{x}x.d(x).P,

the two occurrences of variable x are in two different scopes: the first x refers to a channel whose name is to be written over channel c, and the second x is creating a new scope to represent a channel whose name is read over channel d and potentially subsequently used in P.

We let fn(P) and bn(P) respectively denote the sets of free names and bound names in the π calculus expression P. For example, fn(a(x).0) = {a}, while bn(a(x).0) = {x}. We also let fn(α) and bn(α) respectively denote the sets of free names and bound names in prefixes, as follows: fn(a(x)) = {a}, bn(a(x)) = {x}, fn(\tilde{a}x) = {a, x}, and bn(\tilde{a}x) = fn(τ) = bn(τ) = ∅.

## 3.1.2 Structural Congruence

Two process expressions P and Q are said to be structurally congruent, denoted as P ≡ Q, if they represent the same process, although they may be syntactically different. Figure 3.4 specifies the conditions under which two expressions are structurally congruent.

Variants of α-conversion1 refer to expressions that can be translated into each other by substituting their bound variables with other variable names, respecting the scope of (not capturing) existing free variables. For example, a(x).\tilde{b}x.0 can be α-converted to a(y).\tilde{b}y.0 without changing its meaning: Read a channel name on channel a and write it back on channel b. In this example, we replaced the bound occurrences of x to y in the original expression without changing its meaning. Thus, we can say that a(x).\tilde{b}x.0 ≡ a(y).\tilde{b}y.0. We could not, however, replace variable occurrences of x to b, because in such an erroneous case, we would get the π calculus

$P$ and $Q$ are structurally congruent, $P \equiv Q$, in any of the following cases:

- 1. $P$ and $Q$ are variants of $\alpha$-conversion.
- 2. $P$ and $Q$ are related by the Abelian monoid laws for $|$ and $+$:
  $$
  P \mid Q \equiv Q \mid P \qquad P + Q \equiv Q + P \\
  (P \mid Q) \mid R \equiv P \mid (Q \mid R) \qquad (P + Q) + R \equiv P + (Q + R) \\
  P \mid 0 \equiv P \qquad P + P \equiv P
  $$
- 3. $P$ and $Q$ are related by the unfolding law:
  $$
  A(\tilde{y}) \equiv P[\tilde{y}/\tilde{x}] \quad \text{if } A(\tilde{x}) \triangleq P
  $$
- 4. $P$ and $Q$ are related by the scope extension laws:
  $$
  (\nu x)0 \equiv 0 \\
  (\nu x)(P \mid Q) \equiv P \mid (\nu x)Q \quad \text{if } x \notin \text{fn}(P). \\
  (\nu x)(P + Q) \equiv P + (\nu x)Q \quad \text{if } x \notin \text{fn}(P). \\
  (\nu x)\text{if } u = v \text{ then } P \equiv \text{if } u = v \text{ then } (\nu x)P \quad \text{if } x \notin \{u, v\}. \\
  (\nu x)\text{if } u \neq v \text{ then } P \equiv \text{if } u \neq v \text{ then } (\nu x)P \quad \text{if } x \notin \{u, v\}. \\
  (\nu x)(\nu y)P \equiv (\nu y)(\nu x)P
  $$

Figure 3.4 $\pi$ calculus structural congruence rules.

expression $a(b).\tilde{b}b.0$, in which we would have *captured* the originally free occurrence of $b$ in $a(b).\tilde{b}x.0$, and therefore we would have changed the meaning of the expression.

The second scope extension law is important (when applied from right to left) because it allows to extend the scope of a variable $x$ from a single process $Q$ to the concurrent composition $P \mid Q$, provided it does not capture free occurrences of $x$ in $P$. For example, consider the expression

```
$a(x).P \mid (\nu b)\tilde{a}b.Q.$ (3.1)
```

Assuming that $b \notin \text{fn}(P) \cup \{a\}$, we can apply scope extension to make it structurally congruent to:

```
$(\nu b)(a(x).P \mid \tilde{a}b.Q).$
```

The latter expression can evolve by communication of the concurrent embedded processes over channel $a$ into

```
$(\nu b)(P\{b/x\} \mid Q).$
```

If $b \in \text{fn}(P)$ in expression 3.1, we can $\alpha$-convert $b$ in $(\nu b)\bar{a}b.Q$ to $b'$, where $b' \notin \text{fn}(P)$ and subsequently apply the scope extension law and a communication over channel $a$, resulting in the following expression:

$(\nu b')(P\{b'/x\} \mid Q\{b'/b\})$.

For example, consider expression 3.1 where $P$ is $\bar{b}x.0$ and $Q$ is 0:

$a(x).\bar{b}x.0 \mid (\nu b)\bar{a}b.0$.

We cannot directly apply the scope extension law, since $b$ appears *free* in $P$. However, we can $\alpha$-convert the expression by replacing bound occurrences of $b$ to $d$ in the subexpression $(\nu b)\bar{a}b.0$, resulting in the structurally congruent expression

- $a(x).\bar{b}x.0 \mid (\nu d)\bar{a}d.0$  
- \(\equiv (\nu d)(a(x).\bar{b}x.0 \mid \bar{a}d.0)\)  
- \(\longrightarrow^\tau (\nu d)(\bar{b}d.0 \mid 0)\)  
- \(\equiv (\nu d)(\bar{b}d.0).\)

Notice that we use $\longrightarrow^\tau$ to represent an evolution of the $\pi$ calculus expression without any input from the environment. The final expression can be interpreted as a process that creates a new channel name, $d$, and sends $d$ over channel $b$.

To illustrate process declarations and invocations, consider the following *executor* example:

$\text{Exec}(x) \triangleq x(y).\bar{y}.$ (3.2)

$\text{A}(x) \triangleq (\nu z)(\bar{x}z \mid z.P).$ (3.3)

Notice that we use $\bar{x}z$ to denote the process $\bar{x}z.0$. We will also use $a(x)$ to denote the process $a(x).0$. Also notice that we use $a$ and $\bar{a}$ to denote reading and writing on channel $a$, where the actual value being written and read is unimportant (i.e., it does not appear *free* in the scope of the reading process). What matters is that there is a communication over the channel, signaling synchronization or coordination between processes. That is, $a.P \mid \bar{a}Q \longrightarrow P \mid Q$. Assuming that $z \notin \text{fn}(P)$, the process $\text{A}(x)$ will behave as $P$ when composed with $\text{Exec}(x)$. 

Another useful process declaration enables recursive and nonterminating programs to be modeled:

$!P \triangleq P \mid !P.$

For example, a process, $P$, that can indefinitely receive values on channel $a$ can be modeled in the $\pi$ calculus as:

$P = !a(x).$

```
$\alpha ::= \bar{c}\langle x_1, \dots, x_n \rangle$ Write $x_1, \dots, x_n$ on channel $c$
$c(x_1, \dots, x_n)$ Read $x_1, \dots, x_n$ on channel $c$
```

Figure 3.5 Polydic $\pi$ calculus syntax extension.

If P interacts with another process, $Q = \bar{a}y$, which writes a value over channel $a$, $P \mid Q$ can be unfolded as follows:

```
$P \mid Q = !a(x) \mid \bar{a}y \equiv (a(x) \mid !a(x)) \mid \bar{a}y \equiv (a(x) \mid \bar{a}y) \mid !a(x) \longrightarrow^\tau 0 \mid !a(x) \equiv !a(x) = P$.
```

## 3.1.3 Polydic $\pi$ Calculus

The $\pi$ calculus syntax is monadic, i.e., it only allows for one value to be communicated over a channel at a given interaction between two processes. A useful extension to the syntax to enable multiple values to be communicated when writing to or reading from a channel is shown in figure 3.5.

The intent is that two processes communicate as follows:

```
$\bar{c}\langle x_1, \dots, x_n \rangle.P \mid c(y_1, \dots, y_n).Q \longrightarrow^\tau P \mid Q\{x_1, \dots, x_n/y_1, \dots, y_n\}$.
```

Notice that we cannot simply translate the polyadic calculus into the monadic calculus by expanding the writing process expression $\bar{c}\langle x_1, \dots, x_n \rangle.P$ into $\bar{c}x_1.\bar{c}x_2 \cdots \bar{c}x_n.P$. Instead, we must create a private communication link that is subsequently used to communicate all values over

```
$(\nu d)\bar{c}d.\bar{d}x_1.dx_2 \cdots \bar{d}x_n.P$
```

The channel variable name d must be fresh, i.e., $d \notin \text{fn}(P) \cup \{c, x_1, \dots, x_n\}$, to ensure that we do not capture free variable occurrences, thereby erroneously changing the meaning of process $\bar{c}\langle x_1, \dots, x_n \rangle.P$.

We can then decode the polyadic $\pi$ calculus reading process expression $c(y_1, \dots, y_n).Q$ into

```
$c(d).d(x_1).d(x_2). \cdots d(x_n).Q$,
```

where $d$ is fresh.

The reader may want to take a look at the reference cell example in section 3.4.1 for a more elaborate process expression modeling stateful concurrent programs in the $\pi$ calculus.
