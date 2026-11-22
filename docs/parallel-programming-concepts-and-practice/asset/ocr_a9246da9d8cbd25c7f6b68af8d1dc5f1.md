```
template <
typename value_t,
typename index_t>
value_t accuracy(
    value_t * input,
    value_t * label,
    value_t * weights,
    value_t * bias,
    index_t num_entries,
    index_t num_features,
    index_t num.classes) {
    index_t counter = index_t(0);

    #pragma omp parallel for reduction(+: counter)
    for (index_t i = 0; i < num_entries; ++i) {
        value_t output[num.classes];
        const uint64_t input_off = i*num_features;
        const uint64_t label_off = i*num.classes;

        softmax_regression(input+input_off, output, weights,
                           bias, num_features, num.classes);
        counter += argmax(output, num.classes) ==
    argmax(label+label_off, num.classes);
    }
}

return value_t(counter)/value_t(num_entries);
}
```

Listing 6.12: OpenMP Softmax Regression: accuracy evaluation.

# Gradient Descent-Based Parameter Optimization

The classification performance of our softmax regression classifier is mainly influenced by the choice of the weight matrix $W$ and the bias vector $b$. In the following, we demonstrate how to properly determine a suitable parameter set $\theta = (W, b)$ in a parallel manner. This can be achieved by iteratively updating the parameters based on a gradient descent scheme that minimizes the mismatch of predicted and ground truth labels. Assume that $\vec{y}_i^{(t)}$ are ground truth label entries and $y_j^{(t)}(\theta)$ denote the entries of our predicted label vector. Categorical cross-entropy $H(\vec{y}^{(t)}, y^{(t)}(\theta))$ is a popular measure that determines the agreement between two probability vectors.

```
$H(\vec{y}^{(t)}, y^{(t)}(\theta)) = -\sum_{j=0}^{c-1} \vec{y}_j^{(t)} \cdot \log(y_j^{(t)}(\theta)) \quad \text{for all } i \in \{0, \dots, m-1\} . \quad (6.13)$
```

The aforementioned expression vanishes for two identical label vectors since $1 \cdot \log 1 = 0$ and $\lim_{\lambda \to 0} \lambda \cdot \log \lambda = 0$. The overall loss function $L(\theta) = L(W, b)$ measures the model quality depending on the parameters $\theta = (W, b)$ by averaging the $n$ individual cross-entropy contributions over the