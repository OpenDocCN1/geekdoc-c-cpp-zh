```
# elapsed time (alloc): 2.3118e-05s
# elapsed time (init): 2.89897s
# elapsed time (mult.seq): 1.2596s
# elapsed time (mult.par): 1.25956s
# elapsed time (mult.seq): 1.24758s
# elapsed time (mult.par): 1.273558s
# elapsed time (mult.par): 0.250817s
# elapsed time (mult.par): 0.249425s
# elapsed time (overall): 7.43739s
```

The resulting speedup of roughly 5 and the corresponding parallelization efficiency of 63% are comparable to the handcrafted parallel code for DMV using C++11 threads from Section 4.3. This is quite remarkable considering the fact that we have added only a single line of code to implement parallelization. Note that similarly to vector addition this algorithm is also memory-bound and thus we cannot expect good scalability over a huge amount of CPU cores: an issue that we will address in the next section.

# 6.3 BASIC PARALLEL REDUCTIONS (NEAREST-NEIGHBOR CLASSIFIER)

This section shows how to handle situations where a shared accumulator variable is correctly updated in a parallel context, e.g. the concurrent summation of all entries stored in an array. Later in this chapter, we will generalize this technique to work with any associative binary reduction map. Moreover, we investigate the impact of parallelization granularity on the overall runtime of our programs. This is accomplished by studying the parallel performance of a one-nearest-neighbor (1NN) classifier trained on the popular MNIST dataset consisting of tens of thousands of handwritten digits.

# ONE-NEAREST-NEIGHBOR CLASSIFICATION

One-nearest-neighbor classifiers [4] are among the most versatile classifiers in the field of machine learning. Their only prerequisite is a pairwise distance measure \(dist(X_{test}^{(i)}, X_{train}^{(j)})\) assigning a notion of similarity between two objects \(X_{test}^{(i)}\) and \(X_{train}^{(j)}\). 1NN classifiers often provide reasonable classification accuracy and are easy to implement. The goal of classification is to correctly predict the class labels \(Y_{train}^{(j)}\) for all objects \(X_{test}^{(i)}\) stemming from a test set of unlabeled objects by assigning the corresponding label \(Y_{train}^{(j*)}\) of the nearest instance \(X_{train}^{(j*)}\) from a labeled training set. The label assignment step for a fixed index \(i\) in the test set reads as follows:

\(Y_{test}^{(i)} \leftarrow Y_{train}^{(j*)} \text{ where } j^* = \underset{j}{\text{argmin}} dist(X_{test}^{(i)}, X_{train}^{(j)}) \quad . \quad (6.3)\)

Loosely speaking, you maintain a collection of labeled objects, let us say dogs and cats, and a suitable measure how to compare them to other unlabeled objects. If someone hands you a new animal and asks you whether it is a dog or a cat, you simply compare it to each animal in your collection and determine the most similar one: let us assume it is a cat. Finally, one assigns the label of the nearest instance to the unseen object – in our case it would have been classified as a cat. Notably, this approach allows for the implicit definition of a cat without ever being explicit about what it needs to be a cat. Instead,