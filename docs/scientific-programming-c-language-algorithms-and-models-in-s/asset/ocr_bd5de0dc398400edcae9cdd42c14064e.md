```
#include <stdio.h>
#include <stdlib.h>
#include <time.h>
#define MAX_NUM 10000
#define MAX_BINS 100
int defineInput(double buf[], int max);
void fillDist(double *data, int *bin, double min, double max,
              int n, int nData);
main()
{
    int k, bins, entries, content[MAX_BINS] = {0};
    int seed;
    double xmin, xmax;
    double average = 0., chi2, data[MAX_NUM];
    double expected[MAX_BINS] = {0.};
    seed = time(0);
    srand48(seed);
    entries = defineInput(data, MAX_NUM);
    printf("Give the limits of the distribution\n xmin = ");
    scanf("%lf", &xmin);
    printf("xmax = ");
    scanf("%lf", &xmax);
    do {
        printf("Give the number of intervals\n bins = ");
        scanf("%d", &bins);
    } while ((bins < 0) || (bins > MAX_BINS);
    fillDist(data, entries, xmin, xmax, bins, entries);
    for (k = 0; k < bins; k++) {
        average += (double)content[k];
    }
    average /= (double)bins;
    for (k = 0; k < bins; k++) {
        expected[k] = average;
    }
    chi2 = chiSquare(content, expected, bins);
    printf("Chi2 = %f\n", chi2);
    exit(EXIT_SUCCESS);
}
double chiSquare(int *obs, double *exp, int n) {
    int k;
    double S = 0., t1, t2;
    for (k = 0; k < n; k++) {
        t1 = (double)(obs[k] + k);
        t2 = (*exp + k);
        S += t1 - t2) * (t1 - t2) / t2;
    }
    return S;
}
```