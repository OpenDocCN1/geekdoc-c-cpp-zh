# # Mutual Recursion

> > Alone we can do so little, together we can do so much.
> > — Helen Keller

A method that invokes itself directly within its body is recursive, by definition. However, a recursive method does not necessarily have to call itself. It may call another one that in turn calls it back. Thus, invoking the method can provoke multiple calls to it. This type of recursion is called mutual or indirect.

In general, several methods are mutually recursive when they invoke themselves in a cyclical order. For instance, consider a set of methods {f1, f2, ..., fn}. If f1 calls f2, f2 calls f3, and so on, and finally fn calls back f1, then the methods are said to be mutually recursive. In addition, they do not necessarily have to call each other in a strict cyclical sequence. They could call several methods, including themselves, as illustrated in Figure 9.1, where the arrows indicate method calls (e.g., f8 calls f1 and f4). In the example, only f3 invokes itself directly, but all of the methods are mutually recursive.

When applying mutual recursion the first step consists of breaking up a problem into different problems (not simply subproblems). Afterwards, the recursive solutions to these problems are designed by relying on the solutions to their subproblems. The key observation when using mutual recursion is that when solving some problem P we will use recursive solutions to subproblems that are not necessarily instances of P. Naturally, decomposing the original problem into several different problems requires more work. However, once these problems are defined, the recursive design process is analogous to working with a single method. In other words, we will apply problem decomposition and induction as