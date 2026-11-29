has some natural subtyping properties. In fact, the expected subtyping rule for pairs

```
\frac{\Gamma \vdash S_1 <: T_1 \quad \Gamma \vdash S_2 <: T_2}{\Gamma \vdash \text{Pair } S_1 S_2 <: \text{Pair } T_1 T_2}
```

follows directly from the encoding.

# 26.3.1 EXERCISE [★ ⋆]: Show this.

# Encoding Records

It is interesting to observe that records and record types—including their subtyping laws—can actually be encoded in pure F<: . The encoding presented here was discovered by Cardelli (1992).

We began by defining flexible tuples as follows. They are “flexible” because they can be expanded on the right during subtyping, unlike ordinary tuples.

# 26.3.2 DEFINITION: For each n ≥ 0 and types T1 through Tn, let

```
\{T_i\}^{i \in 1..n} \stackrel{\text{def}}{=} \text{Pair } T_1 (\text{Pair } T_2 ... (\text{Pair } T_n \text{ Top})...).
```

In particular, {} def = Top. Similarly, for terms t1 through tn, let

```
\{t_i\}^{i \in 1..n} \stackrel{\text{def}}{=} \text{pair } t_1 (\text{pair } t_2 ... (\text{pair } t_n \text{ top})...),
```

where we elide the type arguments to pair, for the sake of brevity. (The term top here is just some arbitrary element of Top—i.e., an arbitrary closed, well-typed term.) The projection t.n (again eliding type arguments) is:

```
\text{fst } (\text{snd } (\text{snd } ... (\text{snd } t)...)) \quad n-1 \text{ times}
```

From this abbreviation, we immediately obtain the following rules for subtyping and typing of flexible tuples.

```
\frac{\Gamma \vdash^{i \in 1..n} S_i <: T_i}{\Gamma \vdash \{S_i\}^{i \in 1..n} <: \{T_i\}^{i \in 1..n}} \\
\\
\frac{\Gamma \vdash^{i \in 1..n} t_i : T_i}{\Gamma \vdash \{t_i\}^{i \in 1..n} : \{T_i\}^{i \in 1..n}} \\
\\
\frac{\Gamma \vdash t : \{T_i\}^{i \in 1..n}}{\Gamma \vdash t.n : T_n}
```

Now, let L be a countable set of labels, with a fixed total ordering given by the bijective function label-with-index : N -> L. We define records as follows.