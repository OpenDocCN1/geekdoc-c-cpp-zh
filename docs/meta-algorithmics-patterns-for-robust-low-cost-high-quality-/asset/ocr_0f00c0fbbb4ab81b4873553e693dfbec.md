# Table 6.28 Meta-algorithmic pattern system facts and considerations for the “Best Engine with Absolute Confidence or Weighted Confusion Matrix” second-order meta-algorithmic pattern

| Topic | System Facts and Considerations |
| :--- | :--- |
| Pattern name Related patterns | Best Engine with Absolute Confidence or Weighted Confusion Matrix Best Engine with Differential Confidence or Second Best Engine, Weighted Confusion Matrix, all combinational and hybridized patterns involving a weighted confusion matrix |
| Input considerations | A significant amount of training data is required in order to make the reported confidence values meaningful |
| Output considerations | All engines in the system must provide confidence values, preferably in the form of a weighted output probabilities matrix, or WOPM |
| Decisioning | The pattern—and its five main variants outlined—makes a threshold-based decision upfront. If no confidence value exceeds its threshold, then a Weighted Confusion Matrix approach is performed |
| Scalability | Scaling is linear with the number of engines, since each engine is responsible for reporting its own confidence values. Computing weights for each engine requires negligible additional computation |
| Processing | This pattern—and its variants—require a lot of processing time, since each engine must have reported its confidence values before the pattern can proceed. However, the confidence values can be used for both of the two parts of the pattern |
| Parallelism | The individual engines can be processed in parallel |
| Statistical behavior | The confidence values should be closely associated with probability |
| Repurposability | The information gathered for this pattern can be used for the five variants described, and the confidences can be used for other patterns (e.g., this pattern and the pattern in Section 6.3.8 require the same basic data sets) |
| Domain expertise | No special domain expertise is required |
| Best used on | Systems for which there are a large set of engines, with widely different accuracies. For one large subset of input, the most accurate or second most accurate engine will suffice. For the other, the WOPM is generally accurate |

# 6.4.1 Feedback

The first third-order meta-algorithmic pattern is, in fact, the simple Feedback pattern. This pattern is important inasmuch as it allows two algorithms—a specific algorithm and its inverse—to collaborate in the production of highly accurate output. The Feedback system has one algorithm implementing a specific function. This algorithm must be designed to accept error signals that allow the algorithm to adjust its operation based on errors in the output.

The Feedback pattern relies on the design of an inverse transformation of the algorithm; apply the inverse algorithm to the output to regenerate a second (regenerated) copy of the original input. The regenerated output is then compared to the original input document to check for similarities and differences. An error signal is then fed back to the algorithm (or system of algorithms) to correct the output. This process can be continued iteratively until the error signal is reduced to an acceptable level. If the error signal cannot be reduced to