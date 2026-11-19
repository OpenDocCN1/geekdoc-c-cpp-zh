![](bbox=[0.14, 0.18, 0.49, 0.32])

# # Chapter 4
Optimality Conditions

# ## 1 Introduction

This chapter presents several general optimality conditions to characterize the local and global minima of semidifferentiable or differentiable objective functions f with respect to a subset U of R^n. We first consider the unconstrained differentiable case with several examples including the least and greatest eigenvalues of a symmetric matrix. This last example is used to illustrate the general theorem on the semidifferentiability of an infimum with respect to parameters. We then separately consider the cases of a convex U and of an arbitrary U. We give necessary and sufficient optimality conditions when U and f are both convex. When U is arbitrary, we need to introduce the tangent cone of admissible directions to locally approximate U and we get a necessary optimality condition. A few technical results on cones and dual cones will be needed. The characterization of the dual cones for sets U that are specified by a finite number of affine functional constraints will be given. They will be used in Chapter 5 to deal with equality constraints (Lagrange multipliers theorem), inequality constraints (Karush-Kuhn-Tucker theorem), and the mixed cone.

The chapter is structured as follows. Section 2 is devoted to the unconstrained case of an objective function of class C^2 with several examples. Special attention is given to the generic example of the least and greatest eigenvalues of a symmetric matrix. The explicit expression of their semidifferential with respect to parameters is given using Theorem 5.2 from section 5 in Chapter 3 when the eigenvalue is not simple.

For an abstract constraint set U, we proceed in two steps while relaxing differentiability of the objective function to one of the forms of semidifferentiability introduced in Chapter 3. We first consider the case of a convex U in section 3. Section 3.2 gives a necessary and sufficient condition for a convex Gâteaux differentiable objective function and section 3.3 gives conditions for a semidifferentiable objective function. Finally, section 3.4 gives a necessary and sufficient condition for an arbitrary convex function using the lower semidifferentiability.

In preparation for the case of an arbitrary U, section 4 introduces the notions of admissible directions that are half-tangents to U that generate tangent cones to U. The properties of those cones are studied in sections 4.2 and 4.3. Section 5 introduces the notions of orthogonality, transposition, and dual cones.