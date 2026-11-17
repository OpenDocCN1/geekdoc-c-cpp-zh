# Algorithm 5.11 DERoutine function

```
Precondition: DE population (DEPop), population size (PopSize), size of the individual (PopDimension), best position (BestPosition), current iteration (Iter), the crossover constant (CR) and the scaling factor (F).
function DEROUTINE((DEPop, PopSize, PopDimension, BestPosition, Iter, CR, F)
VectorIndex[2] <- 2 pairwise unique indices
start = ceil(PopDimension x rand())
counter = 0
while rand() < CR and counter < PopDimension do
    DEIndividual(start) = DEPop(BestPosition, start) + (F x DEPop(VectorIndex(1), start) - DEPop(VectorIndex(2), start))
    start = start + 1 > increment start
    counter = counter + 1 > increment counter
return DEIndividual
```

of CR, then the DE crossover schema is applied to the indexed counter in the individual.

The DE schema used in this research is the DE/best/2/bin, which infers that the best individual in the population is used as the base individual which is added to the difference of two randomly indexed individuals (VectorIndex) multiplied by F. The resulting trial individual (DEIndividual) is returned to the calling function as given in Algorithm 5.11.

# 5.10. DEBackwardTransformation Function

The DEBackwardTransformation() function transforms the real values in the DEIndividual to integer values. This is the reserve of the forward transformation, where each value in the individual is multiplied by 999 and the result is divided by 500. The resultant is then added by 1 and rounded to the closest integer as given in Algorithm 5.12.