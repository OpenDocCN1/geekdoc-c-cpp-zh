change is made. In this case, the condition somethingChanged == 0 is true after the cycle of all lattice sites has finished and the program has completed its task. The update procedure is not executed more than MAX_ITER times, thanks to the second while condition. Indeed, if after MAX_ITER attempts the condition somethingChanged == 0 is not verified the program is terminated with an error (this part is included in the program main function and not reported here). Actually, the algorithm always converges and, for any realistic case, it is not plausible it takes an enormous number of iterations to converge. Nevertheless, it is always better to limit, to a very high value, the computational effort that will be requested to a code solving some problem. In this way we also avoid the possibility of executing for days a code that will eventually return a meaningless results, as often happens because of programming errors.

The function siteUpdate is very simple and is shown in Listing 13.10.

```
1 unsigned long int siteUpdate(long int direction,
2 long int site) {
3 long int i, j;
4 char weAreChanging = 0;
5 int n = neighbor[site][direction];
6
7 if (cluster[site].spin <= cluster[n].spin) {
8 if (cluster[site].label < cluster[n].label) {
9 weAreChanging = 1;
10 cluster[n].label = cluster[site].label;
11 } else if (cluster[site].label > cluster[n].label) {
12 weAreChanging = 1;
13 cluster[site].label = cluster[n].label;
14 }
15 }
16 return weAreChanging;
17 }
```

Listing 13.10 The function siteUpdate.

The variable of the site under consideration is compared to the one of the neighboring site. If the two variables are different the function returns the value zero and the next couple of sites is evaluated. We assume the breakdowns are represented by the value -1. Without loss of generality, this program both reconstructs the connected clusters of breakdowns and the connected clusters of variables equal to +1. In this way it is easy to identify only the clusters of the breakdowns. If the two variables are equal to each other, the corresponding labels are read. If the latter are different, the smaller label substitutes the larger one, and the value one returned