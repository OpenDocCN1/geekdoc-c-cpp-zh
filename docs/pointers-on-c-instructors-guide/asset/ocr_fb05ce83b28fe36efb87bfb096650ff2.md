# # 3 Data

# ## 3.1 Questions

Note to instructor: The first few questions ask the students to investigate some behaviors on their own implementation. The answers given describe what the Standard says about each situation; this is far more detailed than students are likely to discover on their own. You may wish to use some of the material in these answers in your presentation.

+   1. Depends; look in `<limits.h>` for the definitions. The location of this include file may vary; on UNIX systems it is typically found in the directory `/usr/include`. For Borland compilers, look in the `include` directory found where the compiler was installed.
+   
+   2. Depends; look in `<float.h>` for the definitions. See above for the location of this file.
+   
+   3. Many compilers will give a warning message. The Standard defines the runtime behavior roughly this way: if the value to be assigned is small enough to fit in the shorter variable, its value is preserved; otherwise, it is implementation dependent. The carefully worded description implies that the implementation may simply discard the high-order bits that don't fit, which on most machines gives the most efficient object code. This is obviously not portable.
+   
+   4. When you compile it, you may get a warning message. The runtime behavior is defined in much the same manner as for integers: If the value fits in the smaller variable, it works; otherwise it is implementation dependent. With floating-point values, though, a value "doesn't fit" only if its exponent is larger than the shorter type can hold. If the exponent fits, there is still the mantissa, which might have more significance than the shorter type can maintain. In this case, the value is replaced with nearest value that can be represented in the shorter variable; it is implementation dependent whether this rounds, truncates, or does something else.
+   
+   5. `enum Change { PENNY = 1, NICKEL = 5, DIME = 10, QUARTER = 25, HALF_DOLLAR = 50, DOLLAR = 100 };`
+   
+   Though the problem did not require it, this declaration gives each symbol a value indicating its actual worth. This would facilitate arithmetic on these values.
+   
+   6. Depends on the implementation; consult the documentation.
+   
+   7. It is needed only for characters, and even then only on machines where the default character is unsigned. It is allowed in other contexts (e.g., `signed int`) only for consistency.