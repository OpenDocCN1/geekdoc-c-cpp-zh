# Algorithm 5.7 repop function

**Precondition:** number of individuals in the population (npop), the sorted population (sortpop) and the probability (prob).

```
function REPOP()(npop, sortpop, prob)
for i <- 1 to npop do
RNums(i) = rand()  ▷ randomly generate a sequence of numbers
rNums <- sort(rNums)  ▷ sort in ascending order
g = 1  ▷ index for sortpop
for i <- 1 to npop do
if rNums(i) < prob(g) then
repop(i) <- sortpop(g)  ▷ copy the sortpop into repop
else
g = g + 1  ▷ increment counter g
return repop
```

# Algorithm 5.8 lengha function

**Precondition:** number of individuals in the population (npop) and the population (pop).

```
function LENGHA()(pop, npop)
for i <- 1 to npop do
len(i) = size(find(pop(i)))  ▷ obtain the size of the position of the corresponding index in the population
return len
```

# 5.7. DEIteration Function

The main input of this research is the application of Discrete Differential Evolution (DDE) algorithm as the optimizer for GMDH. Once the population is created and evaluated for its fitness, the population (pop), input file data (xin), fitness of the population (fit), the crossover constant (CR) and the scaling factor (F) is passed to the DEIteration() function.