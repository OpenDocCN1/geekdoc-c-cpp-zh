![](bbox=[0.11, 0.1, 0.89, 0.41])

Figure 7.10 Koch curve fractal.

after n iterations the length of the curve is (4/3)^n, which approaches infinity as n approaches infinity.

The Koch snowflake is constructed by applying the same process starting with the three segments of an equilateral triangle (i.e., by generating three Koch curves). Figure 7.11 shows the first iterations of the process that generates a Koch snowflake.

From a computational point of view, the problem of generating a Koch curve requires three input parameters: the two endpoints, p and q (which are two-dimensional points on a plane) of an initial line segment, and a finite number of iterations n. The size of the problem is clearly n, since it determines the number of steps needed to generate the fractal image. The simplest case occurs when n = 0, where the algorithm simply draws a line from p to q.

Figure 7.12 shows the decomposition of the problem that we will use for the recursive case. Note that a Koch curve after n iterations consists of four simpler Koch curves after n - 1 iterations. The main mathematical challenge is to define the endpoints of each simpler Koch curve. Figure 7.13 explains one way to obtain them by using vectors. Firstly, the points p and q can be understood as vectors in a plane, as shown in (a). In addition, let v = q - p. The endpoints on the original segment at one and two thirds of the distance from p to q are p + v/3, and p + 2v/3, respectively, as shown in (b) and (c). The last endpoint