```
```
#pragma omp target enter data map(to:a,b,d) map(alloc:c)
#pragma omp target teams distribute parallel for
for (int i = 0 ; i < N; i++)
c[i] = a[i] + b[i];
#pragma omp target update from(c)
#pragma omp target exit data map(delete:b)
#pragma omp target teams
#pragma omp distribute parallel for reduction(+:d[0])
for (int i = 0 ; i < N; i++)
d[0] += a[i] * c[i];
}
#pragma omp target exit data map(from:d) map(release:a,c)
```
```

![](bbox=[0.55, 0.1, 0.8, 0.45])

# FIGURE 8.13

A step-by-step trace of Listing 8.35 and how OpenMP directs affect the data environments when processing two vectors a = b = (1, 2, 3). Only the first elements of the vectors are shown.

A notable thing about the above code is that the scalar result of the computation is defined as an array of one element (d on line 2). This allows the retrieval of the result by the host at line 22 using the target exit data directive.15

On line 5 the target enter data directive allocates the a, b, c, and d arrays on the device and copies the contents of the a, b, and d host values. The value of N is copied over when the teams directive is executed starting at line 7.

Line 11 copies the updated values of c back to the host, before b is deallocated from the device by line 13.

The final result in d[0] is retrieved by line 22, which also decrements the reference counts for a and c. If these counts reach 0, the device data are deleted.

Fig. 8.13 shows the effect of all these pragmas on the host and device data environments during the processing of a set of small vectors.

The map types listed above cannot be used freely with any target data directive. Table 8.2 summarizes the legitimate pairings.