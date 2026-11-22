# TABLE 4-3: The General Optimization Switches

| OPTION | DESCRIPTION |
| :--- | :--- |
| /O1 (~O1) | Optimizes for speed and size. This option is very similar to /O2 except that it omits optimizations that tend to increase object code size, such as the inlining of functions. The option is generally useful where memory paging due to large code size is a problem, such as server and database applications. Note that auto-vectorization is not turned on at /O1, even if it is invoked individually by its fine-grained switch /Qvec. However, at /O1 the vectorization associated with array notations is enabled. |
| /O2 (~O2) | Optimizes for maximum speed. This option creates faster code in most cases. Optimizations include scalar optimizations; inlining and some other interprocedural optimizations between functions/subroutines in the same source file; vectorization; and limited versions of a few other loop optimizations, such as loop versioning and unrolling that facilitate vectorization. |
| /O3 (~O3) | Optimizes for further speed increases. This includes all the /O2 optimizations, as well as other high-level optimizations, including more aggressive strategies such as scalar replacement, data pre-fetching, and loop optimization, among others. |
| /Ox (Windows only) | Full optimization. This option generates fast code without some of the fine-grained option strategies adopted by /O2. |

# Using the General Options on the Example Application

Figure 4-3 shows the results of running the example application on the four target platforms.

+   - The option /O1, an option designed to produce smaller code, runs slower than the other options.

+   - There is no difference between the performance of the /O2 option and the more aggressive /O3 or /Ox options.

There is no guarantee that the more aggressive optimization options will result in your application running faster. In the case of the example application, /O2 seems the best choice.

![](bbox=[0.08, 0.73, 0.55, 0.91])

FIGURE 4-3: The results of running the example application