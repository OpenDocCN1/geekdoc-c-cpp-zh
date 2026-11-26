did not adequately maintain it over subsequent changes. When such documentation gets too far out of sync with the code itself, it can do more harm than good. Therefore, it may be better to invest in a clean well purposed automated test suite than in design and implementation documentation that is not well maintained.

# ## 4.5 Challenges in Testing Specific to CSE

In this section, a number of challenges are discussed that are dominant in, if not unique to, CSE codes as compared to other domains. These include the use of floating-point operations, and model testing, which are unique to CSE codes with physical and mathematical models, and scalability testing, which is specific to CSE codes that need to be run at large scale.

# ### 4.5.1 Floating-Point Issues and Their Impact on Testing

High-performance, fixed-precision floating-point computations are the cornerstone of CSE software, much more so than in most other software-related domains. Even with formal floating-point standards like IEEE 754 in place, the strong need for high flop rates, along with differences in computer architectures and system software, negates the possibility of strictly defining the binary output from such programs [170]. In particular, fixed-precision floating-point computations generally do not obey basic numerical precisions such as the associative, commutative or distributive properties of operations on real numbers. They only approximate these rules up to fixed-point round off. This presents great challenges in developing strong portable test suites and in performing fundamental software verification.

One typically expects to get different binary answers when porting the software to different platforms or by changing the **compiler optimization level**. For example, higher optimization levels may use more aggressive inlining resulting in operations being performed in a different order, or they may relax more rigorous rounding rules.

Another issue set that impacts the results of floating-point computations is the **instruction set** of different processors. For instance, some processors offer a “fused multiple and add” operation d = round(a * b + c) that produces a more accurate result and standard binary floating-point operations.

**Multi-processor computation** can also result in different floating-point results even for mathematically identical algorithms. For example, consider the simple summation of an array of floating-point numbers. One can easily parallelize such a summation by having each process compute a partial sum and then sum up the results across all processes. But since the numbers are now being added in a different order, this can lead to a different result.