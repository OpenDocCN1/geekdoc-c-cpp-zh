

Without auto-vectorization, the compiler produces a separate set of instructions that does the following for each iteration of the loop:

- Reads x[i] and y[i] for the current loop iteration
- Adds them together
- Writes the results in z[i] for the current loop iteration

Array z would be updated 1,024 times. The compiler might even use SSE scalar instructions — that is, instructions that operate on one data item at a time.

If auto-vectorization is enabled, the compiler will use SSE packed instructions rather than scalar instructions. Figure 4-5 shows a scalar and a packed instruction. The first instruction, addss, is a scalar instruction that adds x1 to y1. One calculation is performed on one data item.

![](img/6cf231bd95f5ddb5207149d4a602ff55_131_0.png)

FIGURE 4-5: An example of scalar and packed SSE instructions

The second instruction, addps, is a packed (or vector) instruction that adds x1, x2, x3, and x4 to y1, y2, y3, and y4. One calculation is performed simultaneously on four data items.

By applying the auto-vectorizer to the preceding code snippet, the compiler can reduce the loop count by a factor of four, so only 256 iterations of the loop need be performed, rather than the original 1,024.

## Auto-Vectorization Guidelines

To be amenable to auto-vectorization, any loops must follow the following guidelines:

- The loop trip count must be known runtime at loop entry and remain the same for the duration of the loop.
- The loop counter may be a variable as long as that variable is set before the loop starts and remains unchanged during the loop run.
- The loop cannot be terminated within itself or by some data dependency within the loop, because this would imply an inconstant loop count. By the same considerations, the loop must be a single entry-and-exit loop.
- There must be no backward dependencies between iterations of the loop. If the compiler cannot determine that there are no dependencies, it will assume there are and subsequently not vectorize the loop.
- Loops involving overlapping arrays cannot be vectorized because loop dependencies may occur. Usually the compiler can easily determine if declared arrays overlap, because their addresses are constants. The compiler will assume overlapping arrays have loop dependencies unless told otherwise by the programmer. In simple cases, the compiler can test for overlapping arrays at run time.
- There must be no function calls in a loop. However, inlined functions and elemental functions (as used in array notation) will not cause a problem.

## Turning On Auto-Vectorization

Auto-vectorization is included implicitly within some of the general optimization options, and implicitly switched off by others. It can be further controlled by the auto-vectorization option /Qvec. Normally, the only reason you would use the /Qvec option would be to disable auto-vectorization (that is, /Qvec-) for the purposes of testing.

Here's the default behavior of the general options:

- The general options /o2, /o3, and /ox turn on auto-vectorization. You can override these options by placing the negative option /Qvec- directly on the compiler's command line.
- The general options /od and /o1 turn off auto-vectorization, even if it is specifically set on the compiler's command line by using the /Qvec option.

## Enhancing Auto-Vectorization

When auto-vectorization is enabled, the compiler uses the SSE2 instructions, which were introduced in 2000. If your target CPU is more recent, you can get better performance by using the /Qx<architecture> option, where <architecture> can be one of SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, or AVX.

Table 4-5 shows the speed of the example application on the Sandy Bridge laptop with Turbo Boost Technology disabled. Turning on AVX gives a performance boost of a further 9 percent, compared to using the default auto-vectorization.

TABLE 4-5: Auto-Vectorization Speedup

| SETTING | TIME | SPEEDUP |
|---|---|---|
| SSE2 | 0.293 | 1 |
| AVX | 0.270 | 1.09 |

Using the /Qx option to enhance auto-vectorization causes two potential problems. The moment you build an application using the /Qx option, it will not run on a non-Intel CPU. For example, any application built with /Qx will not run on an AMD device. To solve this, you should use the /arch options rather than the /Qx options, described in the following section.

If you run the optimized application on a generation of Intel CPU that does not support the option you used, the application will fail to run. For example, an application built with /QxAVX will not run on a first-generation Intel Core 2 CPU.

Figure 4-6 shows an example of a message you will get if you run an application on hardware that does not support the level of auto-vectorization you have chosen.

![](img/6cf231bd95f5ddb5207149d4a602ff55_133_0.png)

FIGURE 4-6: Running a mismatched application

## Building for Non-Intel CPUs

If you intend to run code on Intel and non-Intel devices, you should use the /arch:architecture option, where architecture can be ia32, SSE2, SSE3, SSSE3, or SSE4.1.

For example, using the option /arch:SSE4.1 produces an application that will run on any CPU that supports SSE4.1, whether it is an Intel CPU or not.

> If you intend your code to run on a non-Intel processor, do not use the /Qx option; instead, use the /arch: option.

## Determining That Auto-Vectorization Has Happened

You can get a detailed report from the vectorizer by using the /Qvec-report option. The /Qvec-reportn option reports on auto-vectorization, where n can be set from 0 to 5 to specify the level of detail required in the report, as follows:

- n = 0 — No diagnostic information (default if n omitted).
- n = 1 — Reports only loops successfully vectorized.
- n = 2 — Reports which loops were vectorized and which were not (and why not).
- n = 3 — Same as 2 but adds the dependency information that caused the failure to vectorize.
- n = 4 — Reports only loops not vectorized.
- n = 5 — Reports only loops not vectorized and adds dependency information.

When you build the example application with the /Qvec-report1 option, the compiler reports the following:

```
chapter4.c(64) : (col. 5) remark: PERMUTED LOOP WAS VECTORIZED.
series.c(7) : (col. 5) remark: LOOP WAS VECTORIZED.
```

Building with the /Qvec-report4 option gives a list of loops that are not vectorized. Here's a cut-down version of the output:

```
chapter4.c(54): (col. 5) remark: loop was not vectorized: not inner loop.
... lots more like this
chapter4.c(45): (col. 3) remark: loop was not vectorized: nonstandard loop is not a vectorization candidate.
chapter4.c(11): (col. 7) remark: loop was not vectorized: existence of vector dependence.
```

For a further discussion on these types of failures to vectorize, see the next section, “When Auto-Vectorization Fails.” There’s a further development of the auto-vectorized code after IPO has been applied — see the section “The Impact of Interprocedural Optimization on Auto-Vectorization.”

## When Auto-Vectorization Fails

The auto-vectorizer has a number of rules that must be fulfilled before vectorization can happen. When the compiler is unable to vectorize a piece of code, the vectorization report will tell you which rules were broken (provided you have turned on the right level of reporting detail — refer to the section “Determining That Auto-Vectorization Has Happened” earlier in this chapter).

## Error Messages

Following are some of the main report messages associated with non-vectorization of a loop:

- Low trip count — The loop does not have sufficient iterations for vectorization to be worthwhile.
- Not an inner loop — Only the inner loop of a nested loop may be vectorized, unless some previous optimization has produced a reduced nest level. On some occasions the compiler can vectorize an outer loop, but obviously this message will not then be generated.
- Nonstandard loop is not a vectorization candidate — The loop has an incorrect structure. For example, it may have a trip count that is modified within the loop, or it may contain one or more breakouts.
- Vector dependency — The compiler discovers, or suspects, a dependency between successive iterations of the loop. You can invite the compiler to ignore its suspicions by using the #pragma ivdep directive, provided you know that any vectorization would be safe.
- Vectorization possible but seems inefficient — The compiler has concluded that vectorizing the loop would not improve performance. You can override this by placing #pragma vector always before the loop in question.
- Statement cannot be vectorized — Certain statements, such as those involving switch and printk, cannot be vectorized.
- Subscript too complex — An array subscript may be too complicated for the compiler to handle. You should always try to use simplified subscript expressions.

