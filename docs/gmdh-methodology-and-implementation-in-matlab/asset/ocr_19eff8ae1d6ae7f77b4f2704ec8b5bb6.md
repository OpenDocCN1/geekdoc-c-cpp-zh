# Algorithm 5.3 Global Data

Precondition: global declarations from main() function (Algorithm 5.2)

```
1 function Readdata()
2   global informations -> run inform > read in the problem data
3       file
4   global metofcal -> mydata.txt      > read in the data file
5   global N_pop -> mydata.txt
6   global M_NIL -> mydata.txt
7   global pmm -> mydata.txt
8   global M_Generation -> mydata.txt
9   global N_Prediction -> mydata.txt
10 global first_seed -> mydata.txt
11 global CR -> mydata.txt
12 global F -> mydata.txt
13 return globals to main() function (Algorithm 5.2)
```

These variables as passed to the multip() function (Sec. 5.13) to obtain the final objective value as yout for the given input y. Using yout the MRe_Train can be computed as MRe_Train = \(\sum\frac{10^{10} \text{Re}}{10}\) and the MRe_Predict as MRe_Predict = \(\sum\frac{5^{10} \text{Re}}{8}\), where Re is computed as Re = \(\frac{\text{ABS}(y-yout)}{y}\) in Algorithm 5.5.

The final output of the software is the plot of the y against yout<sup>T</sup> as given in Fig. 5.3 as the fitting of the approximation over the obtained values.

# 5.4. Propop Function

The propop() function takes as input the number of individuals in the population (npop), the fitness of the population (fit), the sorted population (sortfit), population (pop) and the maxlength (maxeln). Iterating through the sorted fitness, the relative index in the population is obtained. Taking the size of the index, the relative position of the fitness individual is obtained in the population. This indexed individual is then copied to the sorted population (sortpop).

The fraction of the fitness to its sum total is computed in the array prob. Its cumulative average is then returned to the main12()