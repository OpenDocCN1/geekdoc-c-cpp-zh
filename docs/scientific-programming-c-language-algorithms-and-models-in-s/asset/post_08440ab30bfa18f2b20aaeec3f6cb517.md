
## Computational complexity theory

Computational complexity theory is a branch of theoretical computer science which is mainly concerned with the classification of problems based on the resources required to solve them. The complexity of a problem is defined by how resources required by the best solving algorithm increase with the size N, measured in bits, of the most difficult input (worst case analysis).

A large part of computational complexity theory deals with decision problems, i.e., problems whose solution consists of a simple answer Yes or No. It can be proven that more complicated problems can be reformulated as decision problems. For example, for an optimization problem (in which the minimum of a cost function needs to be determined) the question «What is the minimum cost?» is equivalent to a series of questions of the type «Does there exist a solution with cost C?», for some values of C. Decision problems are grouped together in so-called complexity classes, the most important ones being P and NP. The complexity class P comprises all problems that, even in the worst case, can be solved by a deterministic Turing machine in polynomial time. The problems in the NP class can be solved in the worst case by a non-deterministic Turing machine in polynomial time. Indeed, NP stands for Non-deterministic Polynomial. A deterministic Turing machine is nothing but a mathematical formalization of a normal computer. Instead, its non-deterministic analogue is a hypothetical computer that can be programmed also using the goto statement. In case the program gets to such a statement, the execution concurrently follows in both directions specified by the statement. A similar machine could potentially manage a number of processes exponentially large in N. An alternative definition is that a possible solution to a NP problem can be verified in polynomial time by a deterministic Turing machine.

The NP class certainly contains P, but the question whether P $\neq$ NP remains unanswered so far. The importance of this question is clear from the fact that there exists a one million dollar prize for whoever finds a mathematically rigorous answer. An interesting subset of NP is the NP-complete class. It suffices to find an algorithm solving one of the NP-complete problems in polynomial time, to prove that all problems in NP are solvable in polynomial time. Thus, NP-complete contains the most difficult problems of NP. The figure illustrates a possible structure of the complexity classes (one which is likely to hold, according to the opinion of experts in the field).

![](img/570d1241c963f2cc16893c13be889b10_465_0.png)

## Exercise 15.1 - Computational complexity

Based on the simple classification of algorithms presented here above, make an estimate of the computational complexity of the following problems, or at least indicate to what complexity class they belong:

- verify whether N data are in decreasing order;
- given the positions of N planets, compute their potential gravitational energy;
- compute N!;
- list the permutations of N numbers;
- given a system composed of N spins (i.e., binary variables) $s_i \in \{-1, 1\}$ with $i = 1, \dots, N$, whose energy is $E = \sum_{ij} J_{ij} s_i s_j$ (where all $J_{ij}$ are given in input), find the histogram of the energy $E$ considering all possible configurations of the system (this histogram is called the density of states).

In practice, the problems belonging to the P class are considered to be tractable. The fact that a polynomial algorithm exists ensures it can be solved even for large input sizes. Instead, problems belonging to the NP class, but not the P class, are considered intractable, as the best known solving algorithm takes an exponential time.

These definitions of tractable and intractable problems are obviously a bit arbitrary. For example, having to choose among two algorithms running in a time $N^{10}$ and $e^{0.0001N}$ respectively, we would opt for the exponential one since it is faster for any reasonable value of $N$. The above definitions are very useful though. Indeed, experience teaches us that given a problem for which the best known algorithm is of the exponential type, finding a new polynomial algorithm which solves it, is very difficult. Nevertheless, once a polynomial algorithm has been identified (even with a large value for the exponent), improving this algorithm (by decreasing the value of the exponent) is relatively easy. It is not a coincidence that the vast majority of well-known polynomial algorithms has an exponent $\alpha \le 3$. This justifies the division we introduced between tractable and intractable problems.

In the following sections we illustrate how to calculate the computational complexity of some polynomial sorting algorithms. In section 18.4 some exponential algorithms are described.

## 15.2. A first sorting algorithm: Insertion sort

Sorting a data set is a simple problem with many applications. Very often the sorting algorithm is called by a more complex algorithm which requires a part of the data on which it is working to be sorted. Formally, the data sorting problem can be defined as follows:

input: a set of N datapoints to be sorted, \(\{x_i\}_{i=1,...,N}\), and a binary comparison operator which applied to a couple of data, returns a true value if they are in the right order and false otherwise;
output: a set of N sorted datapoints, \(\{y_i\}_{i=1,...,N}\), which is a permutation of the input data set

For simplicity, but without loss of generality, we always use the larger than operator (<) as comparison operator in this chapter. The following discussion generally applies to any other comparison operator, as long as it has the transitivity property, i.e., if A < B and B < C then A < C.

Let us start with the most simple data sorting algorithm, Insertion sort. The following example explains how this sorting by insertion works.

Imagine having a deck of mixed cards which need to be sorted (this is the set \(\{x_i\}\)). Pick a first card and hold it in your hand. Pick a second card, and compare it to the one you are already holding: if it has a lower value, place it to the left of the first card, otherwise place it to its right. Pick a third card, after comparing it with the other two, insert it in the correct position. By continuing this process until you have finished the deck (and assuming you manage to hold all of them in one hand!) the cards result to be sorted and the set \(\{y_i\}\) is represented by the cards you are holding.

## Hands on 15.1 - Insertion sort

![](img/570d1241c963f2cc16893c13be889b10_467_0.png)

Write a program which reads from a file a data set to be sorted, rearranges it in increasing order using the Insertion sort algorithm and prints the sorted data set on screen (or in stdout).

## Hands on 15.2 - Analysis of Insertion sort

![](img/570d1241c963f2cc16893c13be889b10_467_1.png)

The aim of this exercise is to numerically estimate how the execution time of the Insertion sort algorithm increases with the number N of data to be sorted. To this purpose, create some files containing an increasing number of random numbers (generated with another program for example). A reasonable number of input data varies from N = 100 up to N = 10^4. Execute the program written in the previous exercise while keeping track of the execution time (if you use the Linux operating system, use the shell command time). Plot the execution time as a function of N and estimate how it grows by fitting with a power law function AN^B.

The Listing 15.1 contains an example of a function using the Insertion sort algorithm (the name of the function is due to the fact that in Section 15.2.2 we describe a better function).

```
void naiveInsertSort(float *input, float *output, int size){
  int i, j, k;
  float datum;
  for (i = 0; i < size; i++) {
    datum = input[i];
    j = 0;
    while ((j < i) && (datum > output[j])) {
      j++;
    }
    for (k = i; k > j; k--) {
      output[k] = output[k-1];
    }
    output[j] = datum;
  }
}
```

Listing 15.1 A first version of the Insertion sort algorithm.

The arguments of the function naiveInsertSort are, respectively, the pointer input to the data vector which is to be sorted, the pointer output to the vector where the sorted data are stored, and the length size of both these vectors. It is not necessary to initialize the output vector before passing it to the function (nor is it initialized inside the function) because the function is written in such a way that only those elements of the output vector to which a value has already been assigned are read.

The index i runs along the input vector. Note that the element which is to be inserted at step i of the most external cycle, input[i], has been saved explicitly in a temporary or auxiliary variable, datum (line 6). In this way, if a not very refined compiler were to be used, the program does not recalculate the physical memory location where it is stored, i.e., input[i], at each step of the internal cycle (line 8).
