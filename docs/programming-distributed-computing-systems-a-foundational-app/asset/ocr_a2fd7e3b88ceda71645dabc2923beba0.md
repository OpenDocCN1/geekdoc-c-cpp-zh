# 8.5 Discussion and Further Reading

The Pict programming language (Pierce and Turner, 2000) is the result of exploring the design space of concurrent programming languages based on the $\pi$ calculus, in an analogous way to sequential functional programming languages, such as ML and Haskell, which are based on the $\lambda$ calculus. Pict was created by Benjamin Pierce and David Turner in 1992.

The Nomadic Pict extension, designed by Paweł Wojciechowski, Peter Sewell, and Benjamin Pierce (Sewell et al., 1998, 2010), extends Pict with the notion of mobile agents, to explore distributed and mobile systems programming with the $\pi$ calculus. Nomadic Pict uses a two-level communication architecture to differentiate between location-independent and location-dependent communication.

Chapter 8 has followed to a great extent presentations and examples provided in published research articles and tutorials (Pierce and Turner, 2000; Pierce, 1998; Sewell et al., 2010; Wojciechowski, 2000). Since our focus in this book is on how Pict and Nomadic Pict support concurrent, distributed, and mobile systems programming with the $\pi$ calculus as their basis, we have not treated in detail topics such as types, polymorphism, standard libraries, and program compilation and execution instructions. For detailed treatments of these topics, we refer the interested reader to Pierce (1998) and Wojciechowski (2000).

# 8.6 Exercises

+   1. Pict does not directly support the nondeterministic choice operator in the $\pi$ calculus: $P + Q$. How could you get the same behavior using Pict's operators? Hint: $P + Q$ can be encoded as $(\nu c)(\bar{c} \mid c.P \mid c.Q)$ for a fresh $c$.

+   2. Pict does not support synchronous output in the $\pi$ calculus: $\bar{c}x.P$. How could you get that behavior in Pict? Given the following encoding into the asynchronous polyadic $\pi$ calculus, where $a \notin fv(P) \cup fv(Q)$:
+   \(\bar{c}x.P \triangleq (\nu a)(\bar{c}\langle x, a \rangle \mid a.P)\)
+   \(c(x).Q \triangleq c(x, a).\bar{a} \mid Q)\).
+   
+   (a) Represent it in Pict.
+   (b) Comment on its correctness. Is the behavior the same as what is expected in the synchronous $\pi$ calculus?

+   3. Pict only supports replicated input expressions in the $\pi$ calculus: $!x(y).P$ How could you represent replicated output, e.g., $\bar{x}y$?

+   4. Write an abstract data type for a list in Pict.