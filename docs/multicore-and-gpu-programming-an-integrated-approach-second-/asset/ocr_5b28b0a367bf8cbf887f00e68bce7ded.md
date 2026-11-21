```
if (N > M)
{
    smallDim = M;
    largeDim = N;
}
else
{
    smallDim = N;
    largeDim = M;
}
// compute
for (int diag = 1; diag <= N + M - 3; diag++)
{
    int diaglength = diag;
    if (diag + 1 >= smallDim)
        diaglength = smallDim - 1;
    if (diag + 1 >= largeDim)
        diaglength = (smallDim - 1) - (diag - largeDim) - 1;
}
#pragma omp parallel for default(none) shared(data, diag, <-
    diaglength, N, M)
for (int k = 0; k < diaglength; k++)
{
    int i = diag - k;
    int j = k + 1;
    if (diag > N - 1)
    {
        i = N - 1 - k;
        j = diag - (N - 1) + k + 1;
    }
    data[i][j] = data[i - 1][j] + data[i][j - 1] + data[i - 1][j - 1];
}
```

The important points of the above code are:

+   * The execution in waves requires a change of the loop variables from the original i and j. The new loop control variables represent the wave index (diag in the for statement of line 17) and the member of the wave/group, scanning from bottom left to top right, respectively (k in the for statement of line 26).
+   * There are exactly N + M - 3 waves, but the exact size of each one has to be calculated based on the number of rows (N) and columns (M) of our data table. The size is calculated on lines 19-23 by comparing the wave index with the smaller and bigger of the two dimensions N and M.
+   * The parallel loop of lines 25-36 transforms the two new loop control variables of the original i and j indices so that the statement of line 35 can be executed.