
Evaluating the sums we obtain the time per point:

\( n^{-2}t_{\text{SERIFACR}} = [4l + 4 + (1 + 5 \log_2 n)2^{-l}] \quad + \frac{n_{1/2}}{n} [4l + 8 \times 2^l - 8 + 5 \times 2^{-l} + 5 \log_2 n], \quad (5.146b) \)

where the first square bracket is the normal serial computer operation count † and the second square bracket takes into account the effect of implementation on a parallel computer. We note that the first bracket has a minimum for positive \( l \simeq \log_2(\log_2 n) \) but that the second bracket increases monotonically with \( l \). Thus, for parallel computers which have \( n_{1/2} > 0 \), the minimum in \( t_{\text{SERIFACR}} \) moves to smaller \( l \), as asserted earlier.

† Hockney (1970, 1980) quoted 4.5l for the leading term of the first bracket. This was because scalar cyclic reduction (6 operations per point) was assumed for the solution of the tridiagonal systems, instead of Gaussian elimination as assumed here (5 operations per point). Other assumptions can make minor and unimportant differences to this equation.

The equal performance line between the algorithm with \( l \) levels of reduction and that with \( l + 1 \) is easily found to be given by

\( n_{1/2}/n = [(1 + 5 \log_2 n)2^{-(l+1)} - 4]/(4 + 8 \times 2^l - 5 \times 2^{-(l+1)}). \quad (5.147) \)

The form of equation (5.147) suggests that a suitable parameter plane for the analysis of SERIFACR is the \( (n_{1/2}/n, n) \) phase plane, and this is shown in figure 5.26. The equal performance lines given by equation (5.147) divide the plane into regions in which \( l = 0, 1, 2, 3 \) are the optimum choices. Lines of constant value of \( n_{1/2} \) in this plane lie at \( 45^\circ \) to the axes, and the lines for \( n_{1/2} = 20, 100, 2048 \) are shown broken in figure 5.26. These lines are considered typical for the behaviour, respectively, of the CRAY-1, the CYBER 205, and the average performance of the ICL DAP. For practical mesh sizes (say \( n < 500 \)) we would expect to use \( l = 1 \) or \( 2 \) on the CRAY-1, \( l = 0 \) or \( 1 \) on the CYBER 205, and \( l = 0 \) on the ICL DAP. The lower of the two values for \( l \) applies to problems with \( n < 100 \). Temperton (1979b) has timed a SERIFACR(l) program on the CRAY-1 and measured the optimum value of \( l = 1 \) for \( n = 32, 64 \) and \( 128 \). This agrees with our figure except for \( n = 128 \), where figure 5.26 predicts \( l = 2 \) as optimal. This discrepancy is probably because Temperton uses the Buneman form of cyclic reduction (see Hockney 1970) which increases the computational cost of cyclic reduction and tends to move the optimum value of \( l \) to smaller values. For a given problem size (value of \( n \)), figure 5.26 shows more serial computers (smaller \( n_{1/2} \)) to the left and more parallel computers (larger \( n_{1/2} \)) to the right. We see, therefore, that the more parallel the computer, the smaller is the optimum value of \( l \).

![](img/e827a1dffa5276576313dc41ef4c7c70_560_0.png)

FIGURE 5.26 The \((n_{1/2}/n, n)\) parameter plane for the SERIFACR(l) algorithm. The full curves delineate regions where the stated values of \(l\) lead to the minimum execution time. The broken lines are lines of constant \(n_{1/2}\) corresponding to the CRAY-1 (\(n_{1/2} = 20\)), CYBER 205 (\(n_{1/2} = 100\)), and the average performance of the ICL DAP (\(n_{1/2} = 2048\)). (From Hockney (1983), courtesy of IEEE.)

In the SERIFACR algorithm the vectors are laid out along one or other side of the mesh and never exceed a vector length of \( n \). It is an algorithm suited to computers that perform well on such vectors, i.e. those that have \( n_{1/2} < n \), and/or which have a natural parallelism (or vector length) which matches \( n \). The latter statement refers to the fact that some computers (e.g. CRAY X-MP) have vector registers capable of holding vectors of a certain length (64 on the CRAY X-MP). There is then an advantage in using an algorithm that has vectors of this length and therefore fits the hardware design of the computer. For example, the SERIFACR algorithm would be particularly well suited for solving a \( 64 \times 64 \) Poisson problem on the CRAY X-MP using vectors of maximum length 64, particularly as this machine is working at better than 80% of its maximum performance for vectors of this length. On other computers, such as the CYBER 205, there are no vector registers and \( n_{1/2} \approx 100 \). For these machines it is desirable to increase the vector length as much as possible, preferably to thousands of elements. This means implementing the FCR algorithm in such a way that the parallelism is proportional to \( n^2 \) rather than \( n \). That is to say, the vectors are matched to the size of the whole two-dimensional mesh, rather than to one of its sides. The PARAFACR algorithm that we now describe is designed to do this.

### (ii) The PARAFACR algorithm

Each of the stages of the FCR algorithm can be implemented with vector lengths proportional to \( n^2 \).

- (a) Modify rhs—at each level, \( r \), of cyclic reduction, the modification of the right-hand side can be done in parallel on all the \( n^2 2^{-r} \) mesh points that are involved. Hence, the timing formula becomes

  \( t_s = \sum_{r=1}^l (n_{1/2} + n^2 2^{-r})(3 \times 2^{r-1} + 2). \) (5.148a)

- (b) Fourier analysis—the \( n^2 2^{-1} \) transforms of length \( n \) are performed in parallel as in SERIFACR, but now we use a parallel algorithm, PARAFT, for performing the FFT with a vector length of \( n \). The vector length for all lines becomes \( n^2 2^{-1} \) and the timing equation is

  \( t_b = (n_{1/2} + n^2 2^{-1})4 \log_2 n. \) (5.148b)

The factor 4 replaces the 2.5 in (5.145c) because extra operations are introduced in order to keep the vector length as high as possible in the PARAFT algorithm (see §5.5.4). We also note that the factor \( n \) has moved inside the parentheses in comparing equation (5.145c) with (5.148b), because the vector length has increased from \( n \) to \( n^2 2^{-1} \).

- (c) Solve harmonic equations—the harmonic equations are solved in parallel as in SERIFACR, but we use a parallel formula of cyclic reduction, PARAFACR, instead of Gaussian elimination, for the solution of the tridiagonal systems (see §5.4.3). For the special case of the coefficients previously noted, there are three parallel operations at each of \( \log_2 n \) levels of cyclic reduction. The vector length is \( n^2 2^{-1} \) giving

  \( t_c = (n_{1/2} + n^2 2^{-1})3 \log_2 n. \) (5.148c)

- (d) Fourier synthesis—as stage (b):

  \( t_d = (n_{1/2} + n^2 2^{-1})4 \log_2 n. \) (5.148d)

- (c) Filling-in—at each level, \( r \), \( n^2 2^{-r} \) tridiagonal systems of length \( n \) are to be solved. Using PARAFACR, as in stage (c), the vector length is \( n^2 2^{-r} \). Afterwards a further two operations are required per point, which may also be done in parallel, giving

  \( t_c = \sum_{r=1}^l (n_{1/2} + n^2 2^{-r})(3 \times 2^{r-1} \log_2 n + 2). \) (5.148c)

Summing the above, we find that the time per mesh point for the PARAFACR algorithm is proportional to

\( n^{-2}t_{\text{PARAFACR}} = s + (n_{1/2}/n^3)q \quad (5.149a) \)

where

\( s = \frac{1}{3}\{3 \log_2 n + 1\}l + 4 + (11 \log_2 n - 4)2^{-l} \quad (5.149b) \quad q = 4l + (3 \log_2 n + 1)(2^l - 1) + 11 \log_2 n. \)

The equal performance line between the level \( l \) and \( l + 1 \) algorithms is given by

\( n_{1/2}/n^2 = [(11 \log_2 n - 4)2^{-(l+1)} + \frac{1}{3}\{3 \log_2 n + 1\}]/[4 + (3 \log_2 n + 1)2^l]. \quad (5.149c) \)

The form of equation (5.149c) leads us to choose to plot the results for the PARAFACR algorithm on the \( (n_{1/2}/n^2, n) \) parameter plane, and this is done in figure 5.27. We find that the equal performance lines are approximately vertical in this plane, and conclude that \( l=2 \) is optimal for \( n_{1/2} < 0.1n^2 \), \( l=1 \) for \( 0.1n^2 < n_{1/2} < n^2 \), and \( l=0 \) for \( n_{1/2} > n^2 \). There are no circumstances when more than two levels of reduction are worthwhile, thus justifying our use of the unstabilised FACR algorithm. In particular, for a processor array with as many or more processors than mesh points (\( N \ge n^2 \)), we have \( n_{1/2} = \infty \) and find \( l=0 \). This case corresponds to the solution of a \( 64 \times 64 \) grid problem on the ICL DAP which is an array of \( 64 \times 64 \) processors. The broken line for \( n_{1/2} = 100 \) is shown in figure 5.27, corresponding to the CYBER 205. For all but the smallest meshes (i.e. for \( n \ge 30 \)) we find \( l=2 \) is optimal. The line for \( n_{1/2} = 20 \) is also given, from which we conclude \( l=2 \) is optimal in all circumstances if this algorithm is used on the CRAY-1.

### (iii) SERIFACR/PARAFACR comparison

So far we have considered the choice of the best value of \( l \) for each algorithm. Having optimised each algorithm, we now consider which is the best algorithm to use. This is done by plotting \( t_{\text{SERIFACR}} \) and \( t_{\text{PARAFACR}} \) against
