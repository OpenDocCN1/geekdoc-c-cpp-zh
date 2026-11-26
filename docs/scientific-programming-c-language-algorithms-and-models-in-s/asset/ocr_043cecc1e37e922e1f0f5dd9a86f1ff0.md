extract N extra pseudorandom numbers. On the contrary, in a sequential update the variables are visited in the order in which the graph vertices are numbered. In Listing 19.2 we present a possible function performing an MCS with this latter type of update.

In the function oneSweepSeq the variable site scrolls through the N system variables in sequential order (in the program N has been stored in the variable pGraph->numNodes). This sequential update has two advantages compared to the random order update. First of all, we do not have to generate N pseudorandom numbers at each MCS. Generating a considerable number is always a demanding operation which might have considerable consequences for the execution time when it has to be repeated this many times. For example, when simulating the Ising model on a two-dimensional lattice with cap19_IsingSeq.c whose main function is given in Listing 19.2, the generation of N random numbers per MCS would take about 27 percent more time.

```
void oneSweepSeq(int *s, graphStruct *pGraph, float *prob) {
int j, site, *pNneigh, siteConn, sum;
for (site = 0; site < pGraph->numNodes; site++) {
pNneigh = pGraph->neigh[site];
siteConn = pGraph->conn[site];
sum = 0;
for (j = 0; j < siteConn; j++, pNneigh++) {
sum += s[*pNneigh];
}
sum *= s[site];
if (sum < 0 || FRANDOM < prob[sum]) {
s[site] = -s[site];
}
}
}
```

# Listing 19.2 The function to do a MCS by updating the variables in sequential order.

The second advantage is present only when the model is defined on a regular lattice, where the numeration of the vertices follows a preset order, as in Figure 19.9. In theses cases, the sequential update is much more efficient also because it uses optimally the variables transfered from the RAM to the processor registers. On regular lattices we strongly advice to use the sequential update. As far as the onset of periodic asymptotic regimes is concerned, it is our responsibility to check and possibly undertake appropriate action (in any case, we assume that these are rare events, and that, if they occur, they can be easily solved).