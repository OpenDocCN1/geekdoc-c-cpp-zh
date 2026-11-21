The confusion matrix for the new aggregate-class-based, or simplified, confusion matrix is constructed from the elements of the original 6-class confusion by combining the appropriate elements. For example, the new aggregate class A, comprised original classes 1 and 5, thus collects original confusion matrix elements (1,1), (1,5), (5,1), and (5,5) into the appropriate element. The intersection of aggregate classes A and B, which becomes the new (1,2) element of the simplified matrix, collects original elements (1,2), (1,4), (5,2), and (5,4), while the intersection of aggregate classes B and A collects original elements (2,1), (4,1), (2,5), and (4,5). Proceeding along these lines, we collect nine new elements for the simplified confusion matrix as follows:

| Aggregate class | Assigned class |
|---|---|
| A | 0.71 0.15 (0.07 0.01) (0.04 0.02) |
| | 0.04 0.90 (0.01 0.02) (0.02 0.01) |
| B | 0.02 0.01 (0.82 0.13) (0.01 0.02) |
| | 0.01 0.01 (0.07 0.85) (0.03 0.02) |
| C | 0.04 0.02 (0.03 0.05) (0.75 0.11) |
| | 0.03 0.03 (0.04 0.05) (0.24 0.61) |

When these elements are added, the simplified confusion matrix now becomes

| Aggregate class | Assigned class |
|---|---|
| A | 0.90 | 0.055 | 0.045 |
| B | 0.025 | 0.935 | 0.04 |
| C | 0.06 | 0.085 | 0.855 |

The accuracy of this simplified confusion matrix is once again the mean of the elements in the diagonal, which is 0.897. This means that the error rate for distinguishing aggregate classes A, B, and C is now only 10.3%, as opposed to 22.7% for the original 6-class case. However, this is not the complete story: as we now have to follow this 3-class problem with three separate binary classifications, class 1 versus class 5, class 2 versus class 4, and class 3 versus class 6. But, there are some significant advantages to this aggregation. Firstly, it is usually much easier to create an effective binary classifier than a higher-order classifier, since statistical interaction does not occur with only two variables. Secondly, the primary sources of error have been isolated through aggregation, improving the probability of reducing the overall error rate.

The subsections of the confusion matrix corresponding to the aggregations are used to determine the binary classification accuracy that must be achieved to improve the overall system accuracy. If this accuracy cannot be obtained, then the original classification system, with more classes and less aggregate classes, should be used to make this secondary binary classification. This, and more simply aggregated, system would provide the same or better accuracy with almost certain improvement in processing time.