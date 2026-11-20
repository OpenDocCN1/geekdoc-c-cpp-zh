for example on previous slide, execution of filtered predicate functor proceeds as follows:

+   1. invoke
+      Test_orientation_2<Cartesian<CGAL::Interval_nt<false>>> functor with points ([0,0],[0,0]), ([1,1],[1,1]),
+      ([2·10^50, 2·10^50],[2·10^50, 2·10^50])

+   2. CGAL::sign called for [-1.55414·10^85, 1.55414·10^85], which results in exception being thrown

+   3. exception caught by filtered predicate code

+   4. invoke Test_orientation_2<Cartesian<CGAL::MP_Float>> functor with points (0,0), (1,1), (2·10^50, 2·10^50)

+   5. CGAL::sign called for 0, resulting in return value of 0

+   6. filtered predicate returns 0

critically important that RT used for all arithmetic operations and not **double** (or **float**); otherwise, arithmetic computation done using wrong numeric type, which will prevent predicate from being correct (i.e., exact)