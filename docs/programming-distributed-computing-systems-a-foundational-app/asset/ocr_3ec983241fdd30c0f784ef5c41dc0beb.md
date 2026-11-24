# 7.1.2 Shared or Distributed Memory

Memory or state in concurrency units—such as processes, actors, or join calculus atoms—can be *shared*, where multiple concurrency units have the capability to read it and update it, or *distributed* where only one concurrency unit owns it and can read it, update it, or communicate its content to other units.

The $\pi$ calculus has a *shared memory* model, where multiple processes can read from a shared channel or write to a shared channel. For example, the expression

```
$a(x).P \mid a(y).Q \mid \overline{a}b.R \mid \overline{a}c.S$
```

can evolve according to the $\pi$ calculus operational semantics in several different ways, since all four concurrent processes are sharing channel $a$. Two of the ways it could evolve include

```
$P\{b/x\} \mid Q\{c/y\} \mid R \mid S$
```

and

```
$P\{c/x\} \mid Q\{b/y\} \mid R \mid S$.
```

For a pictorial representation, see figure 7.1.

If $R = \overline{a}d.R'$, expression 7.1 could also evolve as

```
$P\{b/x\} \mid Q\{d/y\} \mid R' \mid \overline{a}c.S$,
```

![](bbox=[0.2, 0.528, 0.856, 0.792])

Figure 7.1 A pictorial representation of shared memory in the $\pi$ calculus.