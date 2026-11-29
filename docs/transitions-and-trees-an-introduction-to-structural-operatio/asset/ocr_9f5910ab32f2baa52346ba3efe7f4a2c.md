+   • Next, assume that \( S_1 \sim_{bss} S_2 \). By definition, this means that for every state \( s \) we have that \( (S_1, s) \rightarrow s' \) if and only if \( (S_2, s) \rightarrow s' \). This immediately tells us that \( (S_2, s) \rightarrow s' \) if and only if \( (S_1, s) \rightarrow s' \), that is, that \( S_2 \sim_{bss} S_1 \). This proves that \( \sim_{bss} \) is symmetric.
+   • Finally, assume that \( S_1 \sim_{bss} S_2 \) and that \( S_2 \sim_{bss} S_3 \). We then have for every state \( s \) that \( (S_1, s) \rightarrow s' \) and only if \( (S_2, s) \rightarrow s' \) and that \( (S_2, s) \rightarrow s' \) if and only if \( (S_3, s) \rightarrow s' \). Again it is easy to see that this implies that \( (S_1, s) \rightarrow s' \) if and only if \( (S_3, s) \rightarrow s' \), that is, that \( S_1 \sim_{bss} S_3 \). This proves that \( \sim_{bss} \) is transitive.

One can also define a notion of semantic equivalence for a small-step semantics. The intuition is as before, namely that two statements have the same behaviour if they yield the same final state when given the same initial state. Here, though, we have to consider *terminating transition sequences*, that is, sequences of the form \( (S, s) \Rightarrow^* s' \).

**Definition 5.6** (Small-step semantic equivalence) Let \( (\Gamma, \Rightarrow, T) \) be the transition system given by the small-step semantics for **Bims**. We say that \( S_1 \) and \( S_2 \) are *semantically equivalent* in the small-step semantics, written \( S_1 \sim_{bss} S_2 \), if for all \( s \in \text{\textbf{States}} \) we have
\( (S_1, s) \Rightarrow^* s' \text{ if and only if } (S_2, s) \Rightarrow^* s' \).

**Problem 5.7** Prove that \( \sim_{bss} \) is an equivalence relation.

**Problem 5.8** Give a small-step semantics of repeat-loops and show that in your semantics we have that \(\text{repeat } S \text{ until } b \sim_{bss} S; \text{while } \neg b \text{ do } S\).

**Problem 5.9** Some programming languages have a general loop construct \(\text{loop } S_1: \text{ exit on } b; S_2 \text{ end}\) whose intended meaning is as follows. First execute \( S_1 \), then check the truth value of \( b \). If \( b \) evaluates to true, then leave the loop. If \( b \) evaluates to false, then execute \( S_2 \) and execute the loop again. Give a big-step semantics for this loop construct. Suggest some reasonable results about semantic equivalence that relate our new loop construct to the repeat-construct and to the while-construct.

# 5.3.1 For-loops

Unlike repeat- and while-loops, for-loops provide a notion of bounded iteration. Our abstract syntax adds the formation rule below to those for **Stm**:

```
\( S ::= \cdots \mid \text{for } x := n_1 \text{ to } n_2 \text{ do } S \).
```