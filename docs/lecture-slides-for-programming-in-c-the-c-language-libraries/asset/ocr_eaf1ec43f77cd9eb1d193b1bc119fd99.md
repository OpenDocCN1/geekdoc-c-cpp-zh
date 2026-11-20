```
1 #include <CGAL/Cartesian.h>
2 #include <CGAL/MP_Float.h>
3 #include <CGAL/Interval_nt.h>
4 #include <CGAL/Filtered_predicate.h>
5 #include <CGAL/Cartesian_converter.h>
6
7 template <class K>
8 struct Test_orientation_2 {
9   using RT = typename K::RT;
10  using Point_2 = typename K::Point_2;
11  using result_type = typename K::Orientation;
12  result_type operator() (const Point_2& p, const Point_2& q,
13   const Point_2& r) const {
14    RT prx = p.x() - r.x();
15    RT pry = p.y() - r.y();
16    RT qrx = q.x() - r.x();
17    RT qry = q.y() - r.y();
18    return CGAL::sign(prx * qry - qrx * pry);
19   }
20 };
21
22 using Kernel = CGAL::Cartesian<double>;
23 using Ia_kernel = CGAL::Cartesian<CGAL::Interval_nt<false>>;
24 using Exact_kernel = CGAL::Cartesian<CGAL::MP_Float>;
25 using Test_orientation = CGAL::Filtered_predicate<
26   Test_orientation_2<Exact_kernel>,
27   Test_orientation_2<Ia_kernel>,
28   CGAL::Cartesian_converter<Kernel, Exact_kernel>,
29   CGAL::Cartesian_converter<Kernel, Ia_kernel>
30 >;
31
32 int main() {
33   double big = 1e50;
34   Kernel::Point_2 p(0.0, 0.0), q(1.0, 1.0), r(2.0 * big, 2.0 * big);
35   Test_orientation orientation;
36   std::cout << orientation(p, q, r) << "\n";
37 }
```