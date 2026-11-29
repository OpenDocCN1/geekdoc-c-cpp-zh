
## Algorithm 3 New Generation

```
i ← 0
while i < popsize do
    parent1 ← select(oldPop, sumfitness)
    parent2 ← select(oldPop, sumfitness)
    crossover(oldPop[mate1], oldPop[mate2], newPop[i], newPop[i + 1])
    newPop[i] ← mutate(newPop[i])
    newPop[i].x ← decode(newPop[i].chrom)
    newPop[i].fitness ← objfunc(newPop[i].x)
    newPop[i + 1] ← mutate(newPop[i + 1])
    newPop[i + 1].x ← decode(newPop[i + 1].chrom)
    newPop[i + 1].fitness ← objfunc(newPop[i + 1].x)
    i ← i + 2
end while
```

where the chromosomes will be split and then join them in such a way that both children get chromosome parts from both parents. This method is shown in figure 3.19. This method of crossover is called one point crossover.

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_237_0.png)

The classical mutation flips every bit of the chromosome with some small probability. Because probability is usually very small, the mutation will most likely flip only one bit.

One of the very important elements is the selection function. Convergence of the optimization highly depends on this function. The two most classic approaches to this function are roulette wheel selection and tournament selection.

The first one is traditionally the first selection type described. It is based on the idea of a roulette wheel, where the pockets are of the size proportional to the fitness of the specimens. Each pocket is for one specimen. This gives a higher chance of selection for better specimens and a lower probability for the weaker solutions.

The second selection algorithm – tournament – works in the following way. It selects randomly two or more specimens, and then it checks which one of them has a higher fitness value. The better one wins. Note that this type of selection can be performed without knowledge of the global fitness distribution. This allows for straightforward implementation on the parallel system. The pseudocode for this selection method is presented in algorithm 4. It is the tournament selection with a tournament of size 2.

## Algorithm 4 Tournament Selection

```
1: i <- random() mod popsize
2: j <- random() mod popsize
3: if oldPop[i].fitness > oldPop[j].fitness then
4: selected <- oldPop[i]
5: else
6: selected <- oldPop[j]
7: end if
```

### 3.5.4. Example Problem Definition

The function that is optimized in this example is very simple. It is the OneMax function, which counts the number of 1's in an array of bits. This function is one of the most common examples in prototyping genetic algorithms.

Formally, given a bit array a of length n, the OneMax function is defined as follows.

OneMax(a, n) = \sum_{i=0}^{n} a_i (3.9)

The problem is to find the array where the sum is maximal. The fitness, or objective, function f for a specimen a of length n is defined as follows.

f(a) = \frac{OneMax(a, n)}{n} (3.10)

This function is normalized to be within the range < 0, 1 > where 1 is the best possible value.

In the sample application, the chromosomes were constructed as shown in listing 3.103. The bits were implemented as an array of chars containing values 1 or 0. The representation of the chromosome is analogous to the one in the classic genetic algorithm. There also was an array of elements instead of one unsigned integer number.

Note that this representation does not need the decode function, because the chromosome is identical to its phenotype.

### 3.5.5. Genetic Algorithm Implementation Overview

The genetic algorithm from now on will be sometimes referred to as GA for short.

The example program is divided into several files:

```
#define specimenbits 63
typedef struct specimen {
    float fitness;
    char c[specimenbits]; // chromosome
} specimen;
```

Listing 3.103: The definition of the specimen used in the example.

- oclga.cpp – The main program. This source code file is responsible for running and configuring the genetic algorithm.
- GeneticAlgorithm.cpp and GeneticAlgorithm.h – The source code for the host part of the genetic algorithm. These files contain the class GeneticAlgorithm.
- ga.cl – This is the OpenCL program file that contains the main part of the genetic algorithm. This is also the place that gathers the other three OpenCL program files using the `#include` directive.
- cfg.cl – The configuration file for the genetic algorithm device code. This file declares where the problem formulation is located – here it is `onemax.cl` – and the configuration of the genetic algorithm – the probability of mutation and crossover.
- declarations.cl – This is the OpenCL program that declares global functions. For example, it defines the function `rand_int` that is used as a pseudo random number generator.
- onemax.cl – This is the problem formulation. It contains fitness function, declaration of data type to store specimen and the crossover and mutation procedures.

Note that construction of the device code should be flexible enough that it can easily implement other problems to solve. The application also uses the common files that contains functions described in the OpenCL Fundamentals chapter.

The host code and the device code fit in 500 lines of code, so the working genetic algorithm can be really compact. Note that this code can be incorporated into some bigger project.

### 3.5.6. OpenCL Program

The OpenCL program implements all the elements needed for the fully functional genetic algorithm. The GA is executed on the OpenCL device, and the host code is only for steering the execution order of the kernels.

The genetic algorithm elements described in the subsection introducing classical genetic algorithms were parallelized. The chosen selection algorithm is the tournament, because it does not need any global fitness information. This method can easily be parallelized. Almost every element of the GA can be parallelized, except for the main loop, which must be executed sequentially.

```
int rand_int(int *seed) {
 unsigned int ret = 0;
 unsigned int xi = (*unsigned int*)seed;
 unsigned int m = 65537 * 67777;

 xi = (xi * xi) % m;
 *seed = (*unsigned int *)&xi;
 return xi % RAND_MAX_GA;
}
```

Listing 3.104: The function producing pseudo random numbers. The OpenCL C code.

### Pseudo Random Number Generator

The first obstacle that the programmer must face is the lack of a pseudo random number generator in the OpenCL C language. It is easy to understand the reason for this fact. The traditional random number generators need some type of counter that will hold the current random seed. This counter is almost always in one instance and is globally available. The random generator gets this counter (the random seed), calculates the pseudo random number and then updates the counter in the way appropriate for the algorithm.

Note that accessing one counter from thousands of threads (work-items) would be bottleneck for the OpenCL program. The accesses to the random seed would have to be serialized, so basically the parallel algorithm would become a sequential algorithm because of the random number generation algorithm.

The solution for this problem is writing some random number generator and using different seeds for different work-items.

The random number generator used in the example is a simple implementation of the Blum Blum Shub pseudo random number generator that was proposed in 1986 by Lenore Blum, Manuel Blum and Michael Shub [26]. Note that any random number generator algorithm can be used in this application. The one used here also uses the pseudo random value generated during the calculation as the next seed. The source code for the helper function from the OpenCL program can be seen in listing 3.104.

When the kernel is called, the random seeds and values for work-items are generated in the following way: Take the fixed random seed, call it s0. Assume the kernel is executed. Let the work-item ID be i. The initial random seed for work item i is s0i = s0 + i. Note that the consecutive random seeds for work-item i would be like s0i+1 = nrs(si) where nrs(x) is some value generated in the function from listing 3.104 – the random number. This value is likely different from the returned pseudo random number. The initial random seed for the next kernel execution would be incremented by the size of the NDRange. This mechanism will be clearly visible in kernels that use the pseudo random number generator and functions that enqueue them.
