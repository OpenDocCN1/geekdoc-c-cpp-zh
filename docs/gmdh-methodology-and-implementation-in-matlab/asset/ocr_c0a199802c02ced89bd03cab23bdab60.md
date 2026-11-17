# Algorithm 5.6 propop function

Precondition: number of individuals in the population (npop), the fitness of the population (fit), the sorted population (sortfit), population (pop) and the maxlength (maxlen)

```
1 function PROPOP()(npop, fit, sortfit, pop, maxlen)
2   for i <- 1 to npop do
3     k = index(sortfit) <- pop     ▷ index of the sorted
     population is in the population
4   s = size(k)     ▷ size of the index
5   for j <- 1 to s do
6     sortpop(j) = pop(j)     ▷ create the sorted population
7   tofit <- sum(fit)     ▷ calculate the total fitness
8   prob <- sortfit/tofit     ▷ divide the sorted fitness by total
     sum
9   prob <- cumsum(prob)     ▷ compute cumulative sum of the
     prob
10  return sortpop, prob
```

The first part of the function generates a sequence of random numbers in rnums array. Comparing this array with the probability array prob, if the generated random number is less than the probability value, the sorted population is copied into the repop population. Iteratively, all the sorted individuals are randomly positioned in the repop population. This population is then returned to the calling function. The outline of this function is given in Algorithm 5.7.

# 5.6. Lengha Function

The lengha() function computes the dimension of each variable in the individual. Starting from an index at the beginning of the population, it computes the size of the corresponding index in the population. The size of the individual (column size) is then stored in the len array and returned to the calling function as shown in Algorithm 5.8.