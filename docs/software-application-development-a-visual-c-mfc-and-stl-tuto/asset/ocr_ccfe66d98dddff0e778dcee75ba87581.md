# # 23 Feedback-Based Signal Propagation

# ## 23.1 INTRODUCTION

The previous chapter concerned the addition of code in preparation for signal propagation in a feedback loop using Newton's method. This work is now extended, where all the Newton-method-based code is added, to allow the computation of a system of nonlinear equations of the form

$$F(x(t)) = x(t) - f(x(t)) = \mathbf{0}$$ (23.1)

for \( t \in [t_0, t_f] \), where \( t_0 \) and \( t_f \) are the initial and final times of the simulation, respectively, and \( x(t) \), \( f(x(t)) \), and \( F(x(t)) \) are the system signal vector, system block operational function vector, and generalized system vector, respectively. Newton's method is used to compute the solution vector, or root \( x(t) \), that satisfies \( F(x(t)) = \mathbf{0} \), and this may be decomposed into the component connection-based signals \( x_i(t) \), for \( i \in [0, s-1] \), of the block diagram, where \( s \) is the total number of block output signals in the model (where there is only one output signal per block).

The main topics discussed herein involve (1) an initial brief exploration of the original Newton-method-based code of Press et al. [1], (2) a C++-oriented transformation of the Newton-method-based code, (3) the addition of the C++-oriented Newton-method-based code into the DiagramEng project to allow the iterative solution of (23.1) to obtain signal values for diagrams involving feedback loops, (4) a discussion of convergence of the Newton method, and (5) testing the Newton-method-based code, when computing a model diagram involving at least one feedback loop, using six case studies.

# ## 23.2 NEWTON-METHOD-BASED SOLVER

A Newton-method-based solver presented by Press et al., in Chapter 9, Root Finding and Nonlinear Sets of Equations, of Refs. [1,2], is used to perform the computation of the (in general) nonlinear system (23.1). Initially the work of Press was transcribed into a Win32 Console Application to test its effectiveness on a small set of both linear and nonlinear, scalar and vector functions, but soon after, a different approach was pursued to improve the readability of the code and make it C++ oriented (see Section 23.3). This initial exploration involved the files: "Newton.cpp/h" and "nrutil.cpp/h" (not included here), which contained the Newton-method-specific code and general Numerical Recipes (NR) utility code, respectively. In addition, the functions ludcmp() and lubksb() of Section 2.3, LU Decomposition and Its Applications, of Press et al. [1,2] were used: the former performs a lower-upper (LU) decomposition of a matrix, and the latter solves a system of linear equations using the LU decomposition performing forward and backward substitution. The function call tree for the initial Win32