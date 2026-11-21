# # CHAPTER 2:
# CONVEX SETS

2.1 Let \( x \in conv(S_1 \cap S_2) \). Then there exists \( \lambda \in [0,1] \) and \( x_1, x_2 \in S_1 \cap S_2 \) such that \( x = \lambda x_1 + (1 - \lambda)x_2 \). Since \( x_1 \) and \( x_2 \) are both in \( S_1 \), \( x \) must be in \( conv(S_1) \). Similarly, \( x \) must be in \( conv(S_2) \). Therefore, \( x \in conv(S_1) \cap conv(S_2) \). (Alternatively, since \( S_1 \subseteq conv(S_1) \) and \( S_2 \subseteq conv(S_2) \), we have \( S_1 \cap S_2 \subseteq conv(S_1) \cap conv(S_2) \) or that \( conv[S_1 \cap S_2] \subseteq conv(S_1) \cap conv(S_2) \).)

An example in which \( conv(S_1 \cap S_2) \neq conv(S_1) \cap conv(S_2) \) is given below:

![](bbox=[0.35, 0.39, 0.7, 0.53])

Here, \( conv(S_1 \cap S_2) = \emptyset \), while \( conv(S_1) \cap conv(S_2) = S_1 \) in this case.

2.2 Let \( S \) be of the form \( S = \{x : Ax \le b\} \) in general, where the constraints might include bound restrictions. Since \( S \) is a polytope, it is bounded by definition. To show that it is convex, let \( y \) and \( z \) be any points in \( S \), and let \( x = \lambda y + (1 - \lambda)z \), for \( 0 \le \lambda \le 1 \). Then we have \( Ay \le b \) and \( Az \le b \), which implies that \( Ax = \lambda Ay + (1 - \lambda)Az \le \lambda b + (1 - \lambda)b = b \), or that \( x \in S \). Hence, \( S \) is convex.

Finally, to show that \( S \) is closed, consider any sequence \( \{x_n\} \to x \) such that \( x_n \in S \, \forall n \). Then we have \( Ax_n \le b \, \forall n \), or by taking limits as \( n \to \infty \), we get \( Ax \le b \), i.e., \( x \in S \) as well. Thus \( S \) is closed.

2.3 Consider the closed set \( S \) shown below along with \( conv(S) \), where \( conv(S) \) is not closed: