
![](img/d287117231c28448f19c5a04242ad440_238_0.png)

### Figure 6.18 Proof by Task Completion (third-order meta-algorithmic pattern)

3-class system with a confusion matrix defined by

| | A | B | C |
|---|---|---|---|
| A | 0.89 | 0.07 | 0.04 |
| B | 0.15 | 0.76 | 0.09 |
| C | 0.09 | 0.07 | 0.84 |

Here the overall accuracy—when each class has the same number of training samples—is the mean of the elements in the main diagonal, or 0.83. Class A is the most likely class to be assigned to a sample (37.7%), followed by class C (32.3%) and class B (30.0%). This pattern, however, relies on the comparison of the binary confusion matrices associated with each pair of classes. The three pairs that can be separated from the confusion matrix above are

The AB confusion matrix is From [ A B ]

| | A | B |
|---|---|---|
| A | 0.89 | 0.07 |
| B | 0.15 | 0.76 |

The AC confusion matrix is From [ A C ]

| | A | C |
|---|---|---|
| A | 0.89 | 0.04 |
| C | 0.09 | 0.84 |

The BC confusion matrix is From [ B C ]

| | B | C |
|---|---|---|
| B | 0.76 | 0.09 |
| C | 0.07 | 0.84 |

### Table 6.30 Meta-algorithmic pattern system facts and considerations for the “Proof by Task Completion” third-order meta-algorithmic pattern

| Topic | System Facts and Considerations |
|---|---|
| Pattern name | Proof by Task Completion |
| Related patterns | Feedback, Confusion Matrix for Feedback, Expert Feedback |
| Input considerations | Statistics collected from ground truthing, augmented by the successful completion of tasks, is used to continuously update the configuration of the system for any/all of input content |
| Output considerations | For this pattern, a good portion of the output is downstream from the meta-algorithm generator. When the overall task or workflow of which the generator is a part completes, that output is fed back to the system and augments the statistics the system uses to decide on its configuration |
| Deciding | The decision on what current meta-algorithmic configuration to use is based on a cost function derived from any or all of seven different considerations as described in the text |
| Scalability | This pattern is infinitely scalable, since new data does not change the complexity or storage needs of the meta-algorithmic pattern. In fact, scaling only helps this pattern, since the more data, the better central tendencies in the statistics enabling the pattern |
| Processing | The amount of processing incurred by the Proof by Task Completion pattern is dependent on the current pattern chosen as a consequence of the ever-growing set of training and training-augmenting content |
| Parallelism | There are no specific parallelism associated with this pattern, although of course multiple generators, each creating output that can later be used to update the configuration, can be run in parallel. The actual meta-algorithmic pattern salient to the current configuration can, of course, use any internal parallelism it has |
| Statistical behavior | The statistical behavior is relatively simple. When a document successfully completes its task, it is used to augment the training set for the particular output |
| Repurposability | The system is repurposable inasmuch as it provides, over time, increasingly valuable training data for the generator(s) associated with the meta-algorithmic pattern(s) |
| Domain expertise | Some domain expertise is required to grade (or relatively weight) the successfully completed output |
| Best used on | Systems intended for a long lifetime, systems in which the cost of an error is high, and systems in which ground truthing (training) is undesirable due to difficulty, expense, time constraints, and so on. |

The AB confusion matrix accuracy is (0.89 + 0.76)/(0.89 + 0.07 + 0.15 + 0.76) = 0.882. The AC confusion matrix accuracy is 0.930, and the BC confusion matrix accuracy is 0.909. Thus, the Confusion Matrix for Feedback pattern dictates that we, as system architects concerned with optimizing overall system accuracy, are encouraged most to look for a generator that can distinguish between classes A and B with good accuracy. The overall accuracy of the system will then be dependent on the accuracy of the generator for distinguishing A versus B and the accuracy of the generator for distinguishing between A and B combined versus C. The latter is derived from the original confusion matrix and is represented by the following binary confusion matrix:

![](img/d287117231c28448f19c5a04242ad440_240_0.png)

### Figure 6.19 Confusion Matrix for Feedback (third-order meta-algorithmic pattern). The training content is collected for the entire set of N classes, and the sum of off-diagonal pairings (Cab + Cba), where c != b, are used to determine which pairs of classes to target with binary generators. As long as further improvement in behavior can be obtained, iterative (including recursive) binary generators can be added to the system

The (A + B) C confusion matrix is From

| | A + B | C |
|---|---|---|
| A + B | 1.87 | 0.13 |
| C | 0.16 | 0.84 |

Here the accuracy is (1.87 + 0.84)/(1.87 + 0.13 + 0.16 + 0.84) = 0.903. However, since 62.3% of the samples are in the correctly labeled (A + B) class—that is, 1.87 is 62.3% of the sum of all the elements in the (A + B) C confusion matrix—the overall system accuracy is 0.84/3.00 + 0.623 x a(A + B), where a(A + B) is the accuracy of the (A + B) generator. Suppose that a domain expert can be found to produce a generator that can distinguish class A from class B with 95% accuracy. Then the overall system accuracy is 0.28 + 0.623 x 0.95 = 0.872. This new overall system accuracy is thus 87.2%, representing a reduction in error rate from 17% to 12.8% (a reduction of 24.7%).

### Table 6.31 Meta-algorithmic pattern system facts and considerations for the “Confusion Matrix for Feedback” third-order meta-algorithmic pattern

| Topic | System Facts and Considerations |
| :--- | :--- |
| Pattern name | Confusion Matrix for Feedback |
| Related patterns | Feedback, Proof by Task Completion, Expert Feedback |
| Input considerations | For this algorithm, the more training data, the better, since the differences in error rates are important |
| Output considerations | Not the system output. Because the pattern results in re-architecting of the system, the results can easily be combined with another meta-algorithmic pattern in a hybridized (larger) meta-algorithmic system |
| Deciding | The primary decision is whether a binary generator (usually a binary classifier) exists that can improve the system behavior for a given pair of data classes |
| Scalability | Readily scalable, although the number of generator pairs scales geometrically, not linearly, as more generators are to the system |
| Processing | Processing costs can be quite heavy if the binary generators require similar processing to the original all-generator processing. In theory, then, up to N – 1 times the processing may be required for an N-generator system |
| Parallelism | Since the flow of the system depends on the output of individual paired generator decisions, it is not in general parallelizable |
| Statistical behavior | Dictated by the off-diagonal confusion matrix elements |
| Repurposability | The binary generators can be reused in other meta-algorithmic systems |
| Domain expertise | Domain expertise is a big benefit for this pattern, but the domain expertise need not be for the entire set of input—only the subset of the input for where specific pairs of generators are selected (i.e., pairs of two classes). In this way, multiple subdomain experts can contribute to the overall system |
| Best used on | Meta-algorithmic systems where two or more sets of generators behave more similarly to each other than to the rest of the generators |

For systems with more than three initial classes, the approach above can be repeated on the reduced-dimension confusion matrix. Important facts and considerations about the Confusion Matrix for Feedback pattern are given in Table 6.31.

## 6.4.4 Expert Feedback

The previous pattern, Confusion Matrix for Feedback, introduced the concept of deconstructing the overall problem space to allow targeted improvement of the overall system behavior. Classification accuracy is the chief target of confusion matrix manipulations. The Expert Feedback pattern, introduced in this section, is reliant on rules and learned constraints that are not derived from the confusion matrix but instead are associated with elements in the confusion matrix.

Figure 6.20 provides the two diagrams necessary for the Expert Feedback pattern. The training phase is used to generate the confusion matrix, and more importantly to provide reasonably large sets of off-diagonal instances (erroneous classifications). Any single generator or meta-algorithmic pattern for combining generators can be used to derive this confusion
