![](bbox=[0.22, 0.09, 0.82, 0.38])

# Figure 6.18 Proof by Task Completion (third-order meta-algorithmic pattern)

3-class system with a confusion matrix defined by

| | A | B | C |
|---|---|---|---|
| A | 0.89 | 0.07 | 0.04 |
| B | 0.15 | 0.76 | 0.09 |
| C | 0.09 | 0.07 | 0.84 |

Here the overall accuracy—when each class has the same number of training samples—is the mean of the elements in the main diagonal, or 0.83. Class A is the most likely class to be assigned to a sample (37.7%), followed by class C (32.3%) and class B (30.0%). This pattern, however, relies on the comparison of the binary confusion matrices associated with each pair of classes. The three pairs that can be separated from the confusion matrix above are

```
The AB confusion matrix is From [ A B ]
                            A [ 0.89 0.07 ]
                            B [ 0.15 0.76 ]
```

```
The AC confusion matrix is From [ A C ]
                            A [ 0.89 0.04 ]
                            C [ 0.09 0.84 ]
```

```
The BC confusion matrix is From [ B C ]
                            B [ 0.76 0.09 ]
                            C [ 0.07 0.84 ]
```