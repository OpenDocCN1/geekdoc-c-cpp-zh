
convenient for thousands of variables as in our case. Moreover, variables cannot be enumerated with indices which is mandatory in our application. The good news is that OpenMP in version 4.5 finally supports parallel reductions over arrays containing an arbitrary number of reduction variables. The syntax is as simple as

```
#pragma omp for reduction(operation:array[lower:length])
```

where operation is a predefined or user-defined reduction identifier, array is a pointer to linear memory, and lower as well as length specify the range of indices being privatized during reduction. Note that so-called `array sections` also support multidimensional arrays but unfortunately do not work out-of-the-box with containers from the standard library.

## Implementation of the Training Step

The implementation of the training step is shown in Listing 6.13. Right after memory allocation for the gradients in Lines 110-111, we immediately spawn a team of threads in Line 114 which stays persistent during the whole process of updating all parameters over `num_iters` iterations. Afterwards, we overwrite the corresponding memory with zeros (Lines 118-125). You might have noticed a novel directive `single` in Line 118 which tells the compiler to execute the following scope with only one thread. This becomes handy if it is not beneficial to parallelize a loop over only a few (here c = 10) indices. The loop starting in Line 131 enumerates the images and is augmented with reduction clauses that support accumulation over the weights in W and bias variables in b. The body of the loop contains the computation of the gradients \(\Delta W\) and \(\Delta b\). The parameters are subsequently adjusted in Lines 164-172. Finally, we free the memory for the gradients.

```
template <
typename value_t,
typename Index_t>
void train(
value_t * input,
value_t * label,
value_t * weights,
value_t * bias,
index_t num_entries,
index_t num_features,
index_t num_classes,
index_t num_iters=32,
value_t epsilon=1e-1) {

// allocate memory for the gradients
value_t * grad_bias = new value_t[num_classes];
value_t * grad_weights = new value_t[num_features*num_classes];

// spawn the team of threads once
#pragma omp parallel
for (uint64_t iter = 0; iter < num_iters; iter++) {

// zero the gradients
#pragma omp single
for (index_t j = 0; j < num_classes; j++)
grad_bias[j] = value_t(0);

#pragma omp for collapse(2)
for (index_t j = 0; j < num_classes; j++)
for (index_t k = 0; k < num_features; k++)
grad_weights[j * num_features + k] = value_t(0);

// compute softmax contributions
#pragma omp for \
reduction(+:grad_bias[0:num_classes]) \
reduction(+:grad_weights[0:num_classes * num_features])
for (index_t i = 0; i < num_entries; i++) {

const index_t inp_off = i * num_features;
const index_t out_off = i * num_classes;

value_t * output = new value_t[num_classes];
softmax_regression(input + inp_off,
output,
weights,
bias,
num_features,
num_classes);

for (index_t j = 0; j < num_classes; j++) {

const index_t out_ind = out_off + j;
const value_t lbl_res = output[j] * label[out_ind];

grad_bias[j] += lbl_res;

const index_t wgt_off = j * num_features;
for (index_t k = 0; k < num_features; k++) {

const index_t wgt_ind = wgt_off + k;
const index_t inp_ind = inp_off + k;
grad_weights[wgt_ind] += lbl_res * input[inp_ind];
}
}
delete [] output;
}

// adjust bias vector
#pragma omp single
for (index_t j = 0; j < num_classes; j++)
bias[j] = epsilon * grad_bias[j] / num_entries;

// adjust weight matrix
#pragma omp for collapse(2)
for (index_t j = 0; j < num_classes; j++)
for (index_t k = 0; k < num_features; k++)
weights[j * num_features + k] -= epsilon *
grad_weights[j*num_features+k]/num_entries;
}
delete [] grad_bias;
delete [] grad_weights;
}
```

Listing 6.13: OpenMP Softmax Regression: parallel training.

## Performance Evaluation

The main function of our softmax regression classifier is shown in Listing 6.14. After reading the images and class labels from disk in Lines 190-191, we alternate the training step acting on the first n = 55,000 images and an accuracy evaluation step on the last m = 10,000 images of the MNIST dataset in an infinite loop.

```
int main() {
const uint64_t num_features = 28;
const uint64_t num_classes = 10;
const uint64_t num_entries = 65000;

std::vector<float> input(num_entries*num_features);
std::vector<float> label(num_entries*num_classes);
std::vector<float> weights(num_classes*num_features);
std::vector<float> bias(num_classes);

load_binary(input.data(), input.size(), "./data/X.bin");
load_binary(label.data(), label.size(), "./data/Y.bin");

while(true) {
TIMERSTART(training)
train(input.data(),
label.data(),
weights.data(),
bias.data(),
55000UL,
num_features,
num_classes);
TIMERSTOP(training)
const uint64_t off_inp = 55000*num_features;
const uint64_t off_lbl = 55000*num_classes;
TIMERSTART(accuracy)
auto acc = accuracy(input.data()+off_inp,
label.data()+off_lbl,
weights.data(),
bias.data(),
10000UL,
num_features,
num_classes);
TIMERSTOP(accuracy)
std::cout << "accuracy.test: " << acc << std::endl;
}
}
```

Listing 6.14: OpenMP Softmax Regression: main function.

The code can be compiled with an OpenMP 4.5 compliant compiler (e.g. GCC 6):

```
g++ -O2 -std=c++14 -fopenmp softmax.cpp -o softmax
```

The single-threaded variant (compiled without -fopenmp flag) executed on a dual socket 32-core Intel Xeon CPU E5-2683 v4 @ 2.10GHz takes roughly 23 seconds to perform 32 updates of the whole parameter set \(\theta = (W, b)\) over \(n = 55,000\) images. In contrast, the time needed for the prediction of \(m = 10,000\) image labels is less than 100 ms. The parallel version utilizing 64 threads achieves a speedup of approximately 40. Both the sequential and the parallel variants compute the same parameter set \((W, b)\) resulting in a classification accuracy of 92.5%.

```
# elapsed time (training): 0.589874s
# elapsed time (accuracy): 0.00157976s
accuracy-test: 0.836
...
# elapsed time (training): 0.583625s
# elapsed time (accuracy): 0.00178474s
accuracy-test: 0.9251
...
```

Note that the program can be stopped after a sufficient amount of iterations by pressing CTRL+C.

## CUSTOM REDUCTION OPERATOR

OpenMP 2.0 features out-of-the-box support for custom reduction maps such as addition, multiplication, and bitwise operators over plain old data types. OpenMP 3.1 added further support for minimum and maximum reduction. This is sufficient for the majority of applications. However, you might encounter code that uses arbitrary precision data types or AVX vector registers. The reduction variable could be a private member of an object manipulated by getter and setter functions. In this case, none of the already discussed declarations of OpenMP can be used for parallel reduction. Fortunately, OpenMP 4.0 introduces a declare reduction directive that allows for the definition of custom reduction operators.

## Theoretical Background of Parallel Reduction

Before we can dive into programming, we have to briefly revisit the mathematical properties of reduction operations. Parallel reduction can be performed on different graph topologies such as linear chains, binary trees or hypercubes. The standard text book example reduces \(n = 2^k\) elements in a binary tree of height \(k\) as shown in Fig. 6.3. Let \(\circ \cdot\) be a binary operation that combines two values; then eight

![](img/060e94bd0995d0022741c9074160fafb_206_0.png)

**FIGURE 6.3**
An example for parallel reduction over an array of size 8. In each of the log<sub>2</sub>(8) = 3 iterations, k we combine two values with a stride of 8/2<sup>k+1</sup>. The final result is stored at position zero.

\(((a_0 \circ a_1) \circ (a_2 \circ a_3)) \circ ((a_4 \circ a_5) \circ (a_6 \circ a_7)) \quad . \quad (6.17)\)

In contrast, the sequential reduction traverses a linear topology:

\((((((a_0 \circ a_1) \circ a_2) \circ a_3) \circ a_4) \circ a_5) \circ ... \quad . \quad (6.18)\)

In order to ensure that both computation schemes calculate the same result, we have to guarantee that for every choice of three values \(a, b, c \in M\) their composition does not depend on the order of parentheses:

\((a \circ b) \circ c = a \circ (b \circ c) \quad \text{for all } a, b, c \in M \quad . \quad (6.19)\)

This mathematical property is called associativity. When dealing with parallel sum-reduction over arrays whose length is not a power of two, we typically round up to the next power of two and fill the remaining slots with zeros. Mathematically speaking, we need a unique neutral element \(e\) such that \(a \circ e = e \circ a = a\) for all choices of \(a \in M\). Furthermore, we assume that the composition of every two elements \(a \circ b\) is again an element in the set \(M\). The whole mathematical structure \((M, \circ)\) consisting of the set \(M = \{e, ...\}\) and an associative binary operation is called *monoid*. Concluding, parallel reduction computes the same result when dealing with monoids.
