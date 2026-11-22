```
continued
> Windows
nmake clean
nmake CFLAGS="/Qipo /Qipo" TARGET="intel_ipo.exe"
intel_ipo.exe
2. Repeat step 1, adding the highest auto-vectorization that works on your platform (SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, AVX). For example, a Sandy bridge would use the following options:
> Linux
make clean
make CFLAGS="-ipo -xAVX" TARGET="intel_ipo.avx.exe"
.intel_ipo.avx.exe
> Windows
nmake clean
nmake CFLAGS="/Qipo /QxAVX" TARGET="intel_ipo.avx.exe"
intel_ipo.avx.exe
```

# Step 5: Use Profile-Guided Optimization

So far, all the optimization methods described have been static — that is, they analyze the code without running it. Static analysis is good, but it leaves many questions open, including:

+   - How often is variable x greater than variable y?
+   - How many times does a loop iterate?
+   - Which part of the code is run, and how often?

# Benefits of Profile-Guided Optimization

PGO uses a dynamic approach. One or more runs are made on unoptimized code with typical data, collecting profile information each time. This profile information is then used with optimizations set to create a final executable.

Some of the benefits of PGO include:

+   - More accurate branch prediction
+   - Basic code block movements to improve instruction cache behavior
+   - Better decision of functions to inline
+   - Can optimize function ordering
+   - Switch-statement optimizer
+   - Better vectorization decisions