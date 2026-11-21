
Suppose that \( f \) has a local extremum on \( \mathscr{C} \) in \( \bar{x} \in \mathscr{C} \) and that the family \( (\nabla g_1(\bar{x}), \dots, \nabla g_Q(\bar{x})) \) is linearly independent in \( \mathbb{R}^D \) (in particular, \( Q \le D \)). Then, there exists real numbers \( \lambda_1, \dots, \lambda_Q \), called *Lagrange multipliers*, such that

\[ \nabla f(\bar{x}) - \sum_{k=1}^Q \lambda_k \nabla g_k(\bar{x}) = 0. \]

Proof. The assumption about the \( g_i \)’s can be reformulated by saying that the matrix with \( D \) columns and \( Q \) rows

\[ \begin{pmatrix} \partial_{x_1} g_1(\bar{x}) & \partial_{x_2} g_1(\bar{x}) & \dots & \partial_{x_D} g_1(\bar{x}) \\ \partial_{x_1} g_2(\bar{x}) & \partial_{x_2} g_2(\bar{x}) & \dots & \partial_{x_D} g_2(\bar{x}) \\ \vdots & \vdots & & \vdots \\ \partial_{x_1} g_Q(\bar{x}) & \partial_{x_2} g_Q(\bar{x}) & \dots & \partial_{x_D} g_Q(\bar{x}) \end{pmatrix} \]

is of rank \( Q \). We can therefore extract an invertible \( Q \times Q \) submatrix. We let \( P = D - Q \ge 0 \). Even though it may involve renumbering the variables, we may suppose that

\[ \Gamma = \begin{pmatrix} \partial_{x_{P+1}} g_1(\bar{x}) & \partial_{x_{P+2}} g_1(\bar{x}) & \dots & \partial_{x_{P+Q}} g_1(\bar{x}) \\ \partial_{x_{P+1}} g_2(\bar{x}) & \partial_{x_{P+2}} g_2(\bar{x}) & \dots & \partial_{x_{P+Q}} g_2(\bar{x}) \\ \vdots & \vdots & & \vdots \\ \partial_{x_{P+1}} g_Q(\bar{x}) & \partial_{x_{P+2}} g_Q(\bar{x}) & \dots & \partial_{x_{P+Q}} g_Q(\bar{x}) \end{pmatrix} \]

is invertible and we decompose \( x \in \mathbb{R}^D \) in the form \( (\bar{x}, y) \in \mathbb{R}^P \times \mathbb{R}^Q \). By theorem 1.4 applied to the function

\[ G : (\bar{x}, y) \in \mathbb{R}^P \times \mathbb{R}^Q \longmapsto (g_1(\bar{x}, y), \dots, g_Q(\bar{x}, y)) \in \mathbb{R}^Q, \]

there exists an open set \( \mathscr{W} \) of \( \mathbb{R}^P \) containing \( \hat{x} \) and a mapping

\[ \varphi : \hat{x} \in \mathscr{W} \longmapsto \varphi(\hat{x}) = (\varphi_1(\hat{x}), \dots, \varphi_Q(\hat{x})) \in \mathbb{R}^Q \]

such that \( g_1(\hat{x}, y) = \dots = g_Q(\hat{x}, y) = 0 \), with \( \hat{x} \in \mathscr{W} \), if and only if \( y = \varphi(\hat{x}) \). Moreover, we have \( y = \varphi(\hat{x}) \). Theorem 1.4 applies because the matrix \( \Gamma \) corresponds to the matrix of partial derivatives of \( (\bar{x}, y) \mapsto (g_1(\bar{x}, y), \dots, g_Q(\bar{x}, y)) \) with respect to the variables \( y \in \mathbb{R}^Q \). We define the following function: \( H : \hat{x} \in \mathscr{W} \longmapsto f(\hat{x}, \varphi(\hat{x})) \in \mathbb{R} \). Since \( (x, \varphi(x)) \in \mathscr{C} \), by assumption, the function \( H \), which is \( C^1 \) on the open set \( \mathscr{W} \), has an extremum in \( \hat{x} \). It follows that

\[ \nabla_{\hat{x}} H(\hat{x}) = 0 = \nabla_{\hat{x}} f(\hat{x}, \hat{y}) + \Phi(\hat{x}) \nabla_y f(\hat{x}, \hat{y}), \]

where \(\Phi\) is the matrix-valued function\(^4\) defined by

\[ \hat{x} \longmapsto \Phi(\hat{x}) = \begin{pmatrix} \partial_{x_1} \varphi_1(\hat{x}) & \partial_{x_2} \varphi_1(\hat{x}) & \dots & \partial_{x_P} \varphi_1(\hat{x}) \\ \partial_{x_1} \varphi_2(\hat{x}) & \partial_{x_2} \varphi_2(\hat{x}) & \dots & \partial_{x_P} \varphi_2(\hat{x}) \\ \vdots & \vdots & & \vdots \\ \partial_{x_1} \varphi_Q(\hat{x}) & \partial_{x_2} \varphi_Q(\hat{x}) & \dots & \partial_{x_P} \varphi_Q(\hat{x}) \end{pmatrix}. \]

Now, for all \( k \in \{1, \dots, Q\} \) and \( \hat{x} \in \mathscr{W} \), we have \( g_k(\hat{x}, \varphi(\hat{x})) = 0 \), so the derivatives with respect to \( \hat{x} \) satisfy

\[ \nabla_{\hat{x}} [g_k(\hat{x}, \varphi(\hat{x}))] = 0 = (\nabla g_k)(\hat{x}, \varphi(\hat{x})) + \Phi(\hat{x})^\mathsf{T} (\nabla_y g_k)(\hat{x}, \varphi(\hat{x})). \]

We can deduce that the matrix with \( Q+1 \) rows and \( D \) columns,

\[ \begin{pmatrix} \partial_{x_1} f(\bar{x}) & \partial_{x_2} f(\bar{x}) & \dots & \partial_{x_P} f(\bar{x}) & \partial_{y_1} f(\bar{x}) & \dots & \partial_{y_Q} f(\bar{x}) \\ \partial_{x_1} g_1(\bar{x}) & \partial_{x_2} g_1(\bar{x}) & \dots & \partial_{x_P} g_1(\bar{x}) & \partial_{y_1} g_1(\bar{x}) & \dots & \partial_{y_Q} g_1(\bar{x}) \\ \vdots & \vdots & & \vdots & \vdots & & \vdots \\ \partial_{x_1} g_Q(\bar{x}) & \partial_{x_2} g_Q(\bar{x}) & \dots & \partial_{x_P} g_Q(\bar{x}) & \partial_{y_1} g_Q(\bar{x}) & \dots & \partial_{y_Q} g_Q(\bar{x}) \end{pmatrix} \]

has rank of at most \( Q \) because these relations show that the first \( P \) columns are expressed as linear combinations of the last \( Q \). We conclude\(^5\) that the \( Q+1 \) lines of this matrix constitute a linearly dependent family in \( \mathbb{R}^D \). Therefore, there exists \( (\mu_0, \mu_1, \dots, \mu_Q) \in \mathbb{R}^{Q+1} \setminus \{0\} \), such that \( \mu_0 \nabla f(\bar{x}) + \sum_{k=1}^Q \mu_k \nabla g_k(\bar{x}) = 0 \). Since \( (\nabla g_1(\bar{x}), \dots, \nabla g_Q(\bar{x})) \) is free in \( \mathbb{R}^D \), we necessarily have \( \mu_0 \neq 0 \). Finally, we let \( \lambda_k = -\frac{\mu_k}{\mu_0} \) to obtain the desired result.

## 1.2. Numerical simulation of ordinary differential equations, Euler schemes, notions of convergence, consistency and stability

### 1.2.1. Introduction

Before beginning, it is worthwhile to recall the stakes of numerical simulation of [1.1]. Even though theorem 1.1 guarantees the existence and uniqueness of solutions, and we have some qualitative information about the solution, as well as some estimates, mostly, formulas relating the time \( t \) and the solution \( y \) of [1.1] are not known at this moment. The main problem lies in finding a sequence of operations that can be efficiently performed by a computer, which can produce an *approximation* of the solution. This approximation procedure is of an essentially *discrete* nature, and numerical analysis precisely involves the study of the relation between discrete and continuous descriptions of the solution. More specifically, for the sake of simplicity, supposing that \( t_{\text{init}} = 0 \), we seek to approach the solution \( t \mapsto y(t) \) of [1.1] on a fixed time interval \( [0, T] \). We introduce a subdivision in that interval \( [0, T] \):

\[ 0 = t_0 < t_1 < \dots < t_N = T \]

for a given integer \( N \neq 0 \). For \( n \in \{1, \dots, N\} \), we can write

\[ \Delta t_n = t_n - t_{n-1}, \]

and

\[ \Delta t = \max \{ \Delta t_n, n \in \{1, \dots, N\} \} > 0. \]

Next, we limit the discussion to the case of a uniform subdivision, where

\[ \Delta t = t_n - t_{n-1} > 0 \quad \text{for all } n \in \{1, \dots, N\}. \]

This seemingly obvious remark is fundamental, the final time \( T \), the interval \( \Delta t \) and the number \( N \) of intervals that form the subdivision are related by

\[ N \times \Delta t = T. \]

In what follows we write \( N = N_{\Delta t} \) to clearly denote this dependence. Given the initial value \( y_0 = y_{\text{init}} \in \mathbb{R}^D \) in the state space, a numerical scheme defines states \( y_1, \dots, y_{N_{\Delta t}} \) that are explicitly calculable and that are supposed to be approximations to the solution at the discrete points \( y(t_1), \dots, y(t_{N_{\Delta t}}) \). It is therefore necessary to distinguish \( y(t_n) \), evaluation of the function \( t \to y(t) \), which is the solution of [1.1] at a time \( t = t_n \) from \( y_n \), the \( n^{\text{th}} \) iterated term of a sequence that is constructed to approximate the solution.

The construction of the approximation is based on the integrated form of the equation

\[ y(t_{n+1}) = y(t_n) + \int_{t_n}^{t_{n+1}} f(s, y(s)) \, ds, \]

which is satisfied for \( n \in \{0, \dots, N-1\} \) and, in fact, used to prove theorem 1.1. The idea is to use formulas from numerical integration, some aspects of which are reviewed in section Appendix 2. The simplest approach consists of the “left rectangle rule”. We thus obtain the recurrence formula

\[ y_{n+1} = y_n + \Delta t \, f(t_n, y_n). \quad [1.11] \]

This is known as the explicit Euler method. If the initial value \( y_0 = y(t_0) = y_{\text{init}} \) is known, this formula effectively defines the elements \( y_1, \dots, y_{N_{\Delta t}} \). If now it becomes necessary to determine its relation to the solution of [1.1] and to know if it indeed provides an approximation of \( y(t_1), \dots, y(T) \). It is also possible to assume a construction based on the right rectangle rule, which gives

\[ y_{n+1} = y_n + \Delta t \, f(t_{n+1}, y_{n+1}). \quad [1.12] \]

This is known as the implicit Euler method. However, this method has one difficulty: the formula does not allow us to directly calculate \( y_{n+1} \) simply by knowing the previous iteration \( y_n \). In order to determine \( y_{n+1} \), it is necessary to solve an equation. More specifically, \( y_{n+1} \) is a zero for the mapping

\[ z \mapsto \Phi(z) = z - y_n - \Delta t \, f(t_{n+1}, z). \]

Therefore, in order to obtain a numerical value for \( y_{n+1} \), it would be necessary to operate a root-finding method for the mapping \( z \mapsto \Phi(z) \) (and, in fact, in that case we would only use an approximation of \( y_{n+1} \), the solution of [1.12]). Nevertheless, we will see that, despite its undeniably greater complexity, the method [1.12] also has advantages with respect to method [1.11] in some cases.

One variant of these methods is the predictor–corrector method, which is defined by the following relations: given \( y_n \), we can write

\[ y^* = y_n + \frac{\Delta t}{2} f(t_n, y_n), \]

\[ y_{n+1} = y_n + \Delta t f(t_n + \Delta t/2, y^*) = y_n + \Delta t f\left(t_n + \Delta t/2, y_n + \frac{\Delta t}{2} f(t_n, y_n)\right).
