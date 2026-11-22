```
fclose(pFile);
fclose(pOutputFile);
return 0;
}
```

# OpenMP

Listing 7-16 implements a pipeline using OpenMP. You will see that

+   - The first and third stages of the pipeline need to run on single threads because of the file I/O operations that are serial in nature.
+   - The second stage of the pipeline uses a single consumer/producer. The processing of the individual numbers in the LineIn array is performed in parallel using the #pragma omp for construct.
+   - The nowait clauses in the first and third stages are added to improve performance.
+   - The arrays LineIn and LineOut that are used to pass data from the different pipeline stages are converted to a two-dimensional array so that each line can be manipulated without causing a data race.
+   - The first line from the file is read before the start of the parallel region and the subsequent reads fetch the line number i + 1.

![](bbox=[0.1, 0.54, 0.16, 0.59])

# LISTING 7-16: An OpenMP pipelined application

```
int main()
{
    FILE *pFile = fopen("..\\Test.Data", "r+");
    if (!pFile) { printf("Couldn't open Test.Data"); exit(999); }

    FILE *pOutputFile = fopen("OpenMP_Squared.Data", "w");
    if (!pOutputFile) { printf("Couldn't open OpenMP_Squared.Data"); exit(999); }

    // preload line 0
    for (int j = 0; j < LINE_LENGTH; j++)
        fscanf(pFile, "%d", &LineIn[0][j]);

#pragma omp parallel
{
    for (int i = 0; i < NUM_LINES; i++)
    {
        // Pipeline STAGE 1
#pragma omp stage single nowait
        {
            // start reading the next line
            // Don't read beyond end
        }
    }
}
```