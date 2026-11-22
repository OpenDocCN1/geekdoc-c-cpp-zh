# The Results

Figure 4-10 shows the results from the various steps applied to the example application in Listing 4-5. The application was run on the Sandy Bridge laptop. In each step, new optimizations were incrementally added to the compiler options. The result labeled “Fix” is where the code in series2.c was modified.

![](bbox=[0.65, 0.14, 0.9, 0.33])

If the application had been built with just the default options, the application would have run at the /O2 setting, giving a run time of 0.211 seconds. At the PGO step, the final speed was 0.064 seconds, giving an impressive speedup of 3.3.

FIGURE 4-10: Applying all the optimization steps results in a speedup of more than 300 percent.

# Step 6: Tune Auto-Vectorization

The auto-vectorizer in the Intel compiler expects a certain standard of code. You can use the compiler’s reporting features to tell you when the compiler was unable to auto-vectorize. The section “When Auto-Vectorization Fails” covers many of the rules and error messages that can help you understand what the compiler is doing. In addition to the compiler’s reporting features, you can also use the GAP option to give you additional advice. Table 4-9 lists some of the differences between the GAP and vectorizer reports.

# TABLE 4-9: Differences Between GAP and Vectorizer Reports

| FEATURE | VECTORIZER REPORTS | GAP |
|---|---|---|
| Executable or usable object produced | Y | N |
| Performs application-wide analysis | N | Y |
| Detects breaking of vectorization rules | Y | Y |
| Gives advice on what to do | N | Y |

It is best that you do not use both /Qguide and /Qvec-report at the same time, because this can lead to confusion; rather, use them sequentially after each other. Don’t be tempted to skip one of these reports, because experience shows that there will be occasions when the vectorizer will emit a message but the GAP option will not give any specific advice.

GAP gives advice on auto-vectorization and auto-parallelization. This section considers only tuning auto-vectorization; Chapter 6, “Where to Parallelize,” discusses using GAP for auto-parallelism.

# Activating Guided Auto-Parallelization

You can activate GAP by using the following option switch:

```
/Qguide=n
```