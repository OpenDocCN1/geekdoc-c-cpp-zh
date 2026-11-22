```
for (index_t id = 0; id < num_threads; id++)
    threads.emplace_back(block_cyclic, id);

for (auto& thread : threads)
    thread.join();
}
```

Listing 4.13: DMV template using a static block-cyclic distribution.

The enumeration of the blocks is accomplished in the outer for-loop (Line 21) using a cyclic indexing scheme with a stride of s = p · c. The access to the entries of a block is realized in the second for-loop (Line 27) with a step size of one. The final for-loop in Line 31 computes the contributions of the scalar product for a fixed value of row. Concluding, the block-cyclic distribution is the most versatile but also the longest solution in terms of source code. One could joke that besides the programming of parallel hardware High Performance Computing is actually the art of correct indexing.

# 4.4 HANDLING LOAD IMBALANCE (ALL-PAIRS DISTANCE MATRIX)

The static distributions in the previous section are called static because the assignment pattern of tasks to threads is predetermined at program start. This implies that we have carefully analyzed the problem beforehand and have subsequently chosen a suitable distribution of threads. This might become difficult if the time taken to process a certain task varies heavily. The case where a few threads still process their corresponding chunk of tasks while others have already finished their computation is called load imbalance. This section shows you how to balance heavily skewed work distributions using static and dynamic distributions of threads. In our example, we compute the all-pairs distance matrix for the MNIST dataset [3]. MNIST consists of 65,000 handwritten digits stored as gray-scale images of shape 28 × 28 with their corresponding labels ranging from zero to nine. Fig. 4.6 depicts 20 typical samples. For our purpose we interpret each of the m = 65,000 images as plain vector with n = 784 intensity values. Assume we store the images in a data matrix Dij = x(i)j of shape m × n where i denotes the m image indices and the index j enumerates the n pixels of each image.

Common tasks in data mining and machine learning are supervised classification and unsupervised clustering of data. Numerous classification algorithms, among others k-nearest neighbor classifiers (kNN) and support vector machines (SVM), but also clustering algorithms such as DBSCAN and spectral clustering, rely on all-pair distance information. In detail, we are interested in the distances/similarities between all pairwise combinations of instances Δij = d(x(i), x(j)) for all i, j ∈ {0, ..., m − 1}. The used distance/similarity measure d : Rn × Rn → R might be a traditional metric induced by the Lp-norm family such as Euclidean distance or Manhattan distance but could also be realized by any symmetric binary function that assigns a notion of similarity to pair of instances. An example for the latter are scalar products, correlation measures such as Pearson or Spearman correlation coefficients, and mutual information. Furthermore, the matrix Δ of shape m × m can be used to construct kernels for SVMs. Popular examples are linear kernels Kij = (x(i) x(j)) or kernels based on radial basis functions Kij = exp(−1/(2σ^2) ||x(i) − x(j)||^2). Putting it short, there are manifold applications that rely on all-pair distance information.

From a theoretical point of view we have to calculate m^2 distance/similarity scores between vectors in R^n. Assuming that the computation of a single score values takes O(n) time, we have to spend