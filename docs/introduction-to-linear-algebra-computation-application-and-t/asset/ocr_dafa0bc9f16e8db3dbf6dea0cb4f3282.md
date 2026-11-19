The result we now prove is an essential fact about bases. Among other reasons we will need it later in this section to define *coordinates*, and coordinates play a major role in linear algebra as we shall see in later sections of this text.

# **Theorem 3.9** Let $v_1, \dots, v_n$ be vectors in a vector space $V$. Then $v_1, \dots, v_n$ form a basis for $V$ iff for each $v \in V$ there exist unique scalars $a_1, \dots, a_n$ such that

```
$$v = a_1 v_1 + \cdots + a_n v_n.$$
```

# **Proof 3.13** Take $v \in V$. By definition of basis (in particular the fact that the basis spans $V$), we know there exist scalars $a_1, \dots, a_n$ such that

```
$$v = a_1 v_1 + \cdots + a_n v_n.$$
```

We need to show that these scalars are unique. To show this, assume there were potentially other scalars $b_1, \dots, b_n$ such that

```
$$v = b_1 v_1 + \cdots + b_n v_n.$$
```

Since both linear combinations equal $v$, we can equate them:

```
$$a_1 v_1 + \cdots + a_n v_n = b_1 v_1 + \cdots + b_n v_n.$$
```

Now collect like terms:

```
$$a_1 v_1 + \cdots + a_n v_n - (b_1 v_1 + \cdots + b_n v_n) = 0.$$
```

```
$$(a_1 - b_1)v_1 + \cdots + (a_1 - b_1)v_n = 0.$$
```

We now have a linear combination of $v_1, \dots, v_n$ equaling zero. Since $v_1, \dots, v_n$ are linearly independent this implies

```
$$a_1 - b_1 = 0, \dots, a_n - b_n = 0,$
```

and so

```
$$a_1 = b_1, \dots, a_n = b_n.$$
```

Hence, we have proved the uniqueness of the representation. We leave the proof of the reverse implication as an exercise.