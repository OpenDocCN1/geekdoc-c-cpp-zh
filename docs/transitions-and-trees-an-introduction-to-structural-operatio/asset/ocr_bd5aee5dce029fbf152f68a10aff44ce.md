All rules found in Table 4.3 are structural, since they are syntax-directed. Moreover, every rule that we have described so far is compositional in the sense of page 35, that is, the transitions in the premise make use only of the immediate constituents of the piece of syntax mentioned in the conclusion. In other words, with rules of this kind, we can find the state change of a composite statement by finding the state changes made by the immediate constituents of the statement.

However, the rule (WHILE-TRUEBss) fails to be compositional. This is due to the fact that the premise has an occurrence of **while b do S**. The reason for this is that our semantic description of the execution of a **while**-loop is *recursive* by nature – we execute the loop by first evaluating the condition. If b evaluates to true, we execute the loop body and then re-enter the loop.

# 4.2.2 On building derivation trees

The big-step transition rules describe the intended behaviour of an arbitrary **Bims** statement, and in fact the derivation tree of a transition $\langle S, s \rangle \rightarrow s'$ contains all information concerning the execution of the statement $S$ in start state $s$.

# A large example

We shall now go through a large example which is meant to illustrate the construction of a derivation tree for a transition. As always, it is a good idea to have pencil and paper ready when reading the text.

We consider the statement

```
S = i:=6; while i ≠ 0 do (x:= x + i;i:= i-2)
```

and let s be the state given by sx = 5. Is there a transition $\langle S, s \rangle \rightarrow s'$? If so, what is $s'$? By constructing a derivation tree we can find $s'$. Along the way we discover all the intermediate states of the computation, as we shall now see.

We have defined the transition relation $\rightarrow$ as exactly those transitions that can be concluded from the transition rules by starting from the axioms. So if there is a transition $\langle S, s \rangle \rightarrow s'$, this *by definition* tells us that there must be a derivation tree whose root is labelled by the transition

```
$\langle \text{i:=6; while i} \neq 0 \text{ do (x:= x + i;i:= i-2)}, s \rangle \rightarrow s'$.
```

We shall now construct this derivation using the top-down recursive strategy outlined previously.

Since our transition rules are syntax-directed, the root transition must