
message referring to? One way to find out which message refers to which loop is to comment out the call to Series1() and Series2() in turn and see which messages disappear from the vectorization report. After experimenting, it is clear that the call to Series2() is the cause of the vector-dependency message. By commenting out the sumy++ in the loop and the sumy-- in the AddY() function, the dependency is removed, as shown in Listing 4-1.

```
LISTING 4-1: Modifications to the AddY function

series.c
double Series2(int j)
{
    int k;
    double sumy = 0.0;
    for( k=j; k>0; k--)
    {
        // sumy++;
        sumy = AddY( sumy, k);
    }
    return sumy;
}

addy.c
double AddY( double sumy, int k )
{
    // sumy--;
    sumy = sumy + (double)k;
    return sumy;
}

code snippet Chapter4\\4-1\\series.c and addy.c
```

Making the preceding changes has a positive impact on performance, improving it by an additional 20 percent.

You can try out IPO for yourself in Activity 4-4.

### ACTIVITY 4-4: BUILDING THE EXAMPLE APPLICATION USING INTERPROCEDURAL OPTIMIZATION OPTIONS

In this activity you use the IPO options to build the code from Listing 4-5.

1. Build and run the application using the /Qipo option:
   - Linux
     ```
     make clean
     make CFLAGS='-ipo' TARGET='intel_ipo.exe'
     .\\intel_ipo.exe
     ```
   - Windows
     ```
     nmake clean
     nmake CFLAGS=/Qipo TARGET="intel_ipo.exe"
     intel_ipo.exe
     ```

2. Repeat test 1, adding the highest auto-vectorization that works on your platform (SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, AVX). For example, a Sandy Bridge would use the following options:
   - Linux
     ```
     make clean
     make CFLAGS="-ipo -xAVX" TARGET="intel_ipo.avx.exe"
     .\intel_ipo.avx.exe
     ```
   - Windows
     ```
     nmake clean
     nmake CFLAGS=/Qipo /QxAVX TARGET="intel_ipo.avx.exe"
     intel_ipo.avx.exe
     ```

## Step 5: Use Profile-Guided Optimization

So far, all the optimization methods described have been static — that is, they analyze the code without running it. Static analysis is good, but it leaves many questions open, including:

- How often is variable x greater than variable y?
- How many times does a loop iterate?
- Which part of the code is run, and how often?

### Benefits of Profile-Guided Optimization

PGO uses a dynamic approach. One or more runs are made on unoptimized code with typical data, collecting profile information each time. This profile information is then used with optimizations set to create a final executable.

Some of the benefits of PGO include:

- More accurate branch prediction
- Basic code block movements to improve instruction cache behavior
- Better decision of functions to inline
- Can optimize function ordering
- Switch-statement optimizer
- Better vectorization decisions

### The Profile-Guided Optimization Steps

Carrying out PGO involves three steps, as shown in Figure 4-9.

![](img/6cf231bd95f5ddb5207149d4a602ff55_146_0.png)

1. Compile your unoptimized code with PGO:
   - Windows — icl /Qprof-gen prog.c
   - Linux — icc -prof-gen prog.c

This instruments the code to collect profile information when run. This step automatically disables some optimizations if they are inadvertently left on.

2. Make multiple runs with different sets of typical data input; each run automatically produces a dynamic information (.dyn) file.

Each .dyn file is given a different name and resides by default in the release directory of the project.

The test data in the example runs must be representative of typical usage scenarios; otherwise, profile-guided feedback has the potential of harming the overall performance of the final executable. It is important that you directly remove unmerged files before the final build; otherwise, runs representing wrong data sets will be averaged and incorporated into the final feedback information used by the optimizations. For example, if you change your code during test runs, you need to remove any existing .dyn files before creating others with the new code.

3. Finally, switch on all your desired optimizations and do a feedback compile with PGO to produce a final PGO executable:
   - Windows — icl /Qprof-use prog.c
   - Linux — icc -prof-use prog.c

PGO uses the results of the test runs of the instrumented program to help apply the final optimizations when building the executable. For example, the compiler can decide whether a function is worth inlining by using the profile feedback information to establish how often the function is called.

The various .dyn files are averaged to produce a single version, which is then used. After step 3 has completed, the files are deleted.

### TABLE 4-7: PGO Compiler Options

| LINUX | WINDOWS | DESCRIPTION |
| :--- | :--- | :--- |
| -prof-gen | /Qprof-gen | Adds PGO instrumentation, which creates a .dyn file every time the instrumented application is run |
| -prof-use | /Qprof-use | Uses collected feedback from all the .dyn files to create the final optimized application |
| -prof-gen=srcpos | /Qprof-gen:srcpos | Creates extra information for use with the Intel code coverage tool |
| -opt-report-phase=pgo | /Qopt-report-phase:pgo | Creates a PGO report |

### TABLE 4-8: The Results of Using PGO

| PLATFORM | IPO | PGO | SPEEDUP |
| :--- | :--- | :--- | :--- |
| Core 2 laptop | 0.370 | 0.261 | 1.42 |
| SNB without Turbo Boost | 0.264 | 0.198 | 1.33 |
| SNB with Turbo Boost | 0.189 | 0.141 | 1.34 |
| Xeon workstation | 0.211 | 0.131 | 1.61 |

### ACTIVITY 4-5: BUILDING THE EXAMPLE APPLICATION USING PROFILE-GUIDED OPTIMIZATION OPTIONS

In this activity you use the general optimization options to build the code from Listing 4-5.

1. Build the application from Listing 4-5, enabling PGO generation:
   - Linux
     ```
     make reallyclean
     make CFLAGS="-prof-gen" TARGET="intel.pgo.gen.exe"
     ```
   - Windows
     ```
     nmake reallyclean
     nmake CFLAGS="/Qprof-gen" TARGET="intel.pgo.gen.exe"
     ```

Notice the reallyclean target, which deletes any intermediate PGO files that might be lying around.

2. Run the program intel.pgo.gen.exe.

Look in the directory where you ran the program. A .dyn file should have been created.

3. Rebuild the application, telling the compiler to use the dynamic information you just generated:
   - Linux
     ```
     make clean
     make CFLAGS="-prof-use" TARGET="intel.pgo.exe"
     ```
   - Windows
     ```
     nmake clean
     nmake CFLAGS="/Qprof-use" TARGET="intel.pgo.exe"
     ```

4. Run the program intel.pgo.exe. You should see a significant improvement in performance.

One of the main optimizations the PGO does on the example code is to change the instructions generated for the initialization of matrix b, especially where the variable denominator is used:

```
// initialize matrix b;
for (i = 0; i < N; i++) {
 for (j=0; j<N; j++) {
 for (k=0;k<DENOM_LOOP;k++) {
 sum += m / denominator;
 }
 }
 b[N*i + j] = sum;
}
```

Try to confirm that this is the case. Hint: generate an optimization report using /Qopt-report-phase:pgo (Linux: -opt-report-phase=pgo). Also, generate an assembler file using the /S (Linux: -s) option to see which different instructions are generated by the compiler. Be sure to delete or rename the assembler file afterward, because make's default rules will try to build them into your application the next time you do a build.

### The Results

Figure 4-10 shows the results from the various steps applied to the example application in Listing 4-5. The application was run on the Sandy Bridge laptop. In each step, new optimizations were incrementally added to the compiler options. The result labeled “Fix” is where the code in series2.c was modified.

![](img/6cf231bd95f5ddb5207149d4a602ff55_149_0.png)

If the application had been built with just the default options, the application would have run at the /O2 setting, giving a run time of 0.211 seconds. At the PGO step, the final speed was 0.064 seconds, giving an impressive speedup of 3.3.

FIGURE 4-10: Applying all the optimization steps results in a speedup of more than 300 percent.

## Step 6: Tune Auto-Vectorization

The auto-vectorizer in the Intel compiler expects a certain standard of code. You can use the compiler’s reporting features to tell you when the compiler was unable to auto-vectorize. The section “When Auto-Vectorization Fails” covers many of the rules and error messages that can help you understand what the compiler is doing. In addition to the compiler’s reporting features, you can also use the GAP option to give you additional advice. Table 4-9 lists some of the differences between the GAP and vectorizer reports.

### TABLE 4-9: Differences Between GAP and Vectorizer Reports

| FEATURE | VECTORIZER REPORTS | GAP |
|---|---|---|
| Executable or usable object produced | Y | N |
| Performs application-wide analysis | N | Y |
| Detects breaking of vectorization rules | Y | Y |
| Gives advice on what to do | N | Y |

It is best that you do not use both /Qguide and /Qvec-report at the same time, because this can lead to confusion; rather, use them sequentially after each other. Don’t be tempted to skip one of these reports, because experience shows that there will be occasions when the vectorizer will emit a message but the GAP option will not give any specific advice.

GAP gives advice on auto-vectorization and auto-parallelization. This section considers only tuning auto-vectorization; Chapter 6, “Where to Parallelize,” discusses using GAP for auto-parallelism.

### Activating Guided Auto-Parallelization

You can activate GAP by using the following option switch:

```
/Qguide=n
```
