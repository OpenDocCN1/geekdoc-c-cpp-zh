slows down beyond that. BridJ is still under development and the developer is planning to extend the performance “knee” to sixteen arguments. The BridJ build used here was dated July 18, 2012.

# Invoking C Methods With Simple Arguments

![](bbox=[0.15, 0.165, 0.86, 0.48])

# Figure 4-1. Invoking Native Methods with Simple Integer Arguments

The next set of timings, in Figure 4-2, are for calling methods with input-only double array arguments of length 200. These are the methods `sadouble1()` and `sadouble2()` from Listing 4-2. As expected, the two fastest cases are the ones where the data is allocated natively.

When the array data is on the Java side, BridJ has the fastest invocation times. SWIG is slower because it assumes the arrays are input and output. Thus, it converts the data back into Java even when not needed.

With array data on the native side, BridJ has a slight edge on SWIG in this test. The BridJ proxy was specified using the `getPeer()` approach to pass the array’s native address, which is a mechanism similar to the one that SWIG uses.

A separate comparison, in Figure 4-3, compares BridJ’s two ways of passing arrays. There is a big speed difference between the two approaches that may or may not be significant depending on how much time the body of the method takes.