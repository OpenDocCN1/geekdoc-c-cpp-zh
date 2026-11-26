# 7.4 Applications

In this Section we discuss two easy, but interesting, applications of modular programming of general utility by defining some functions which can be reused in possibly very different contexts.

# 7.4.1 Histograms

A common problem in data analysis is the need to represent data by histograms. There exist numerous, very complete and professional programs to do this job. Often though, they force the user to work in a given environment. There also exist histogram library packages where the user can call only those functions that are needed in the program. Nevertheless, it is an interesting exercise to create an original program to produce histograms. The basic version of such a program, at least the algorithmic part, is rather easy to write. The Listing 7.10 contains a complete program filling a histogram with variable limits and number of intervals, and printing it with ASCII characters.

```
1 #include <stdio.h>
2 #include <stdlib.h>
3 #include <time.h>
4 #define MAX_NUM 10000
5 #define MAX_BINS 100
6 int defineInput(double *data, int *bin, double min, double max,
7 void fillDist(double *data, int *bin, double min, double max,
8 int n, int *nData);
9
10 void printHist(int *bin, int nData);
11
12 main()
13 {
14 int k, bins, entries, content[MAX_BINS] = {0};
15 int seed;
16 double xmin, xmax;
17 double data[MAX_NUM];
18 seed = time(0);
19 srand48(seed);
20 fillInput(data, MAX_NUM);
21 printf("Give the limits of the histogram\n xmin = ");
22 scanf("%lf", &xmin);
23 printf("%f xmax = ");
24 scanf("%lf", &xmax);
25 do {
26 printf("Give the number of bins = ");
27 scanf("%d", &bins);
28 } while (bins < 0 || bins > MAX_BINS);
29 fillDist(data, content, xmin, xmax, bins, entries);
```