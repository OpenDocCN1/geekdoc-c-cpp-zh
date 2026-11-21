# Table 6.11 Example of the output probabilities matrix (OPM) used for the decision in the “Confusion Matrix” second-order meta-algorithmic pattern, operating on a single sample (which actually is from class C). While Classifiers 1 and 4 identify class B as the correct class, Classifiers 2 and 3 identify class A as the correct class. Interestingly, the combination of the four classifiers identifies Class C as the correct class (the sum for class C is the highest, at 1.52)

| | Classifier | | | | |
|---|---|---|---|---|---|
| Output Probabilities Matrix | 1 | 2 | 3 | 4 | Sum |
| Classifier confidence (usually probability) output for class | A | 0.08 | 0.48 | 0.44 | 0.11 | 1.11 |
| | B | 0.51 | 0.13 | 0.24 | 0.49 | 1.37 |
| | C | 0.41 | 0.39 | 0.32 | 0.40 | 1.52 |

The output of the individual sample OPM (specifically, the “sum” column, furthest right in Table 6.11) can be used as one input in the generation of a full confusion matrix. Since the correct class is class C, the sums are entered as follows into the “class C” row of a confusion matrix such as that shown in Table 6.12.

Two more samples—one each from class A and class B—are analyzed using the OPM in Tables 6.13 and 6.14. In Table 6.13, the sample is correctly classified as belonging to class A, while in Table 6.14 the sample is incorrectly identified as belonging to class C. The output of these three samples—Tables 6.11, 6.13, and 6.14—are collected in the confusion matrix of Table 6.15.

The information in Table 6.15 shows how a confusion matrix is populated by multiple OPM. The accuracy (mean of the diagonal elements) is 41%, even though two of the three classifications were correct. Table 6.16 is the digital summarization of Table 6.15. Here the accuracy is 67% but none of the probabilities are retained. Either approach—that of Table 6.15 or 6.16—is a legitimate means of converting the OPM into a confusion matrix.

Having provided this introduction to the OPM and showing its relationship with the confusion matrix, we turn to its use in meta-algorithms. Figure 6.7 outlines how it is deployed. When new content to be classified is obtained, each classifier provides a ranked set of output with associated probability values normalized to 1.0. These probability values represent the classifier output (computed classification) values provided in Tables 6.11, 6.13, and 6.14. Ideally, they represent the relative confidence the classifier has in each class. If not, they can

# Table 6.12 Confusion matrix with one data set, the output of Table 6.11, entered. The entries—1.11, 1.37, and 1.52—are normalized to sum to 1.0 and entered into the row corresponding to the correct classification (class C)

| | Classifier Output (Computed Classification) | | |
|---|---|---|---|---|
| Confusion Matrix | A | B | C |
| True class of the samples (input) | A | 0.00 | 0.00 | 0.00 |
| | B | 0.00 | 0.00 | 0.00 |
| | C | 0.28 | 0.34 | 0.38 |