

Table 6.9 Meta-algorithmic pattern system facts and considerations for the “Tessellation and Recombination” first-order meta-algorithmic pattern

| Topic | System Facts and Considerations |
|---|---|
| Pattern name | Tessellation and Recombination |
| Related patterns | Tessellation and Recombination with Expert Decisioner (expert rules guide the recombination approach) |
| Input considerations | No special requirements |
| Output considerations | The rules for recombination for the basic pattern are generally based on voting (otherwise, please see the addition of the expert decisioner in Section 6.3.3) |
| Decisioning | Domain knowledge is generally required for the recombination portion of the algorithm |
| Scalability | In theory, the addition of another generator could result in significant additional tessellation. In practice, there are a diminishing number of new elements created as more generators are added due to the generally high degree of correlation for the outputs of the plurality of generators |
| Processing | Since each generator is used in creating the tessellation, processing costs increase as the number of generators increases |
| Parallelism | Parallelism occurs at the generator level. To the extent that the generators themselves are crafted to be processed in parallel, further parallel processing can be used |
| Statistical behavior | The recombination can be guided by domain-specific statistics |
| Repurposability | In general, the rules for tessellation and especially recombination are specific to the domain, and not highly repurposable |
| Domain expertise | The tessellation generally requires little domain expertise. The recombination, however, often requires a considerable amount of domain expertise |
| Best used on | Complicated problem spaces, especially those in which the number of possible outputs is similar to or greater than the number of generators. Like the Confusion Matrix pattern, it can also be used to create results that none of the individual generators list as their highest ranked result—a process called emergence |

required for the tessellation and recombination, making this the most complicated of the first-order patterns. And, with this, we move on to the second-order meta-algorithmic patterns.

## 6.3 Second-Order Meta-algorithmics

More complicated patterns comprise the second-order meta-algorithms. A new set of analysis tools—namely, output space transformation, confusion matrices, and expert decisioners—is required for these second-order meta-algorithmic patterns. In addition, second-order patterns can represent conditional combinations of two simpler, first-order, patterns.

### 6.3.1 Confusion Matrix and Weighted Confusion Matrix

The first of the second-order meta-algorithmic patterns is the Confusion Matrix pattern (Simske, Wright, and Sturgill, 2006), which is in some ways a combination—and extension—of the Voting and the Predictive Selection patterns. Its variant, the Weighted Confusion Matrix pattern, is more generally applicable to the combinational second-order patterns, where the different generators have different confidence values (weights).

In spite of its name, this pattern uses individual instances (events) that, when accumulated, generate a confusion matrix. A confusion matrix is a two-dimensional matrix wherein each column contains the samples of the classifier output (computed classification) and wherein each row contains the samples in the true class. The confusion matrix is also known as the error matrix or the contingency table (Stehman, 1997).

Table 6.10 Sample confusion matrix with three classes. 94% of the samples belonging to class A are classified correctly; 85% of the samples belonging to class B are classified correctly; and 88% of the samples belonging to class C are classified correctly. The off-diagonal elements indicate the misclassifications, of which roughly half are misclassified as belonging to class A

| Normalized Confusion Matrix | Classifier Output (Computed Classification) Prediction | | | |
|---|---|---|---|---|
| | A | B | C | |
| True class of the samples (input) | | | | |
| A | 0.94 | 0.03 | 0.03 | |
| B | 0.08 | 0.85 | 0.07 | |
| C | 0.08 | 0.04 | 0.88 | |

Table 6.10 provides an example of simple confusion matrix. The matrix is normalized so that each row sums to 1.0, corresponding with 100% of the occurrences of the specific class of the true samples. The confusion matrix is very useful for diagnosing the types of errors that occur. In Table 6.10, for example, the overall classification accuracy is 89% (the mean of the diagonals of the matrix), and 8% of true samples of both classes B and C are identified—that is, misclassified—as belonging to class A.

The Confusion Matrix pattern, and many of the subsequent complex meta-algorithmic patterns, are based, at least in part, on the output probabilities matrix (OPM), in which each of the classifiers (a generator used to produce class membership as its output) reports its estimate of confidence (usually, but not always, as a probability) for classification for each possible class. A simple OPM example, where there are three classes of input and four classifiers, and a single test sample from class C is analyzed, is given in Table 6.11. In this table, the confidence values, or weights, are indeed probabilities. For some generators, however, only a relative ranking of outputs is provided, and so the confidence values must be manufactured to sum to 1.0, and will not usually directly relate to probabilities.

In the example of Table 6.11, class C is the correct classification. However, Classifier 1 identifies class B as the classification for the sample considered, since the confidence weighting for the sample (0.51) is higher than for class A (at 0.08) or class C (at 0.41). Similarly, Classifiers 2, 3, and 4 identify class A, class A, and class B, respectively, as the classification for the sample considered. In the example, the overall classification made by the combination of all the classifiers is for class C, since the sum of partial probabilities for class C (1.52) is greater than for class A or class B. This is an example of an emergent result, wherein the output of the OPM—the enabling technology of the Confusion Matrix pattern—provides the correct result (class C) even though none of the individual classifiers were correct.

Table 6.11 Example of the output probabilities matrix (OPM) used for the decision in the “Confusion Matrix” second-order meta-algorithmic pattern, operating on a single sample (which actually is from class C). While Classifiers 1 and 4 identify class B as the correct class, Classifiers 2 and 3 identify class A as the correct class. Interestingly, the combination of the four classifiers identifies Class C as the correct class (the sum for class C is the highest, at 1.52)

| | Classifier | | | | |
|---|---|---|---|---|---|
| Output Probabilities Matrix | 1 | 2 | 3 | 4 | Sum |
| Classifier confidence (usually probability) output for class A | 0.08 | 0.48 | 0.44 | 0.11 | 1.11 |
| B | 0.51 | 0.13 | 0.24 | 0.49 | 1.37 |
| C | 0.41 | 0.39 | 0.32 | 0.40 | 1.52 |

The output of the individual sample OPM (specifically, the “sum” column, furthest right in Table 6.11) can be used as one input in the generation of a full confusion matrix. Since the correct class is class C, the sums are entered as follows into the “class C” row of a confusion matrix such as that shown in Table 6.12.

Two more samples—one each from class A and class B—are analyzed using the OPM in Tables 6.13 and 6.14. In Table 6.13, the sample is correctly classified as belonging to class A, while in Table 6.14 the sample is incorrectly identified as belonging to class C. The output of these three samples—Tables 6.11, 6.13, and 6.14—are collected in the confusion matrix of Table 6.15.

The information in Table 6.15 shows how a confusion matrix is populated by multiple OPM. The accuracy (mean of the diagonal elements) is 41%, even though two of the three classifications were correct. Table 6.16 is the digital summarization of Table 6.15. Here the accuracy is 67% but none of the probabilities are retained. Either approach—that of Table 6.15 or 6.16—is a legitimate means of converting the OPM into a confusion matrix.

Having provided this introduction to the OPM and showing its relationship with the confusion matrix, we turn to its use in meta-algorithms. Figure 6.7 outlines how it is deployed. When new content to be classified is obtained, each classifier provides a ranked set of output with associated probability values normalized to 1.0. These probability values represent the classifier output (computed classification) values provided in Tables 6.11, 6.13, and 6.14. Ideally, they represent the relative confidence the classifier has in each class. If not, they can

Table 6.12 Confusion matrix with one data set, the output of Table 6.11, entered. The entries—1.11, 1.37, and 1.52—are normalized to sum to 1.0 and entered into the row corresponding to the correct classification (class C)

| | Classifier Output (Computed Classification) | | |
|---|---|---|---|---|
| Confusion Matrix | A | B | C | |
| True class of the samples (input) | A | 0.00 | 0.00 | 0.00 | |
| B | 0.00 | 0.00 | 0.00 | | |
| C | 0.28 | 0.34 | 0.38 | | |

