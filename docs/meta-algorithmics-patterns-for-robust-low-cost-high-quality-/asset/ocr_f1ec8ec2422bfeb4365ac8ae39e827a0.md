| Topic | System Facts and Considerations |
| :--- | :--- |
| Pattern name | Confusion Matrix and its associated Weighted Confusion Matrix |
| Related patterns | Confusion Matrix with Output Space Transformation (Probability Space Transformation), Majority Voting or Weighted Confusion Matrix, Best Engine with Absolute Confidence or Weighted Confusion Matrix, Confusion Matrix for Feedback |
| Input considerations | The individual classifiers must provide, at minimum, ranked preferences for their classification. The system architect may need to provide her own set of probabilities if only a ranking is provided—for example, if N rankings are provided, the rankings can be given values Np, (N − 1)p, …, 2p, p where the sum of this is 1.0 (e.g., if N = 4, p = 0.1) |
| Output considerations | The decision process is unambiguous, making the decision output straightforward |
| Decisioning Scalability | The maximum sum of scores identifies the class Adding new classifiers or scores requires classifier-specific training—complexity increases with the addition of either, meaning that in general scaling is expensive both in terms of training and run-time processing costs |
| Processing | Since each classifier is used for the generation of the output probabilities matrix, the processing costs are high |
| Parallelism | The classifiers may be processed in parallel |
| Statistical behavior | The combination of probability matrix and weighting use provides significant flexibility to the design. Further flexibility can be added, if needed, using the related Confusion Matrix with Output Space Transformation pattern |
| Repurposability | The pattern is instantly repurposable if one or more of the classifiers must be removed (e.g., for cost reasons) |
| Domain expertise | Because of the unambiguous nature of the decision process, significant domain expertise is generally not required |
| Best used on | Classification systems of all types |

of the Probability Space Transformation pattern is to modify the probability curves of one or more classifiers. This is performed to coordinate the behavior of the probability differences between consecutively ranked classes among the multiple engines, as introduced in Simske, Wright, and Sturgill (2006). Under certain circumstances such a transformation of the output probability space, p, can result in significantly improved classification accuracy. One simple mapping is given by

```
p → p^α .
```

This signifies the mapping of an output probability p, where 0.0 ≤ p ≤ 1.0, to p^α , where α > 0.0. When there are N classifiers, no more than N − 1 classifiers need to be transformed, since N − 1 is the number of degrees of freedom in coordinating N outputs. This was validated in Simske, Wright, and Sturgill (2006), where the value for α was varied over the range 0 to 10^6 ,