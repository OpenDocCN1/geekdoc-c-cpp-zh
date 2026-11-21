Table 6.33 Sample Sensitivity Analysis pattern, third configuration (sensitivity to weighting) output. Here, the weighting on each classifier was increased by 25% (the “1+”, “2+”, and “3+” rows) or decreased by 25% (the “1−”, “2−”, and “3−” rows). Weights are shown nonnormalized except for the default weights. The data indicate that the weight for Classifier 3 should be increased relative to Classifiers 1 and 2, and also that the weight of Classifier 1 should be increased relative to that of Classifier 2

| Configuration | Classifier 1 | Classifier 2 | Classifier 3 | Overall Classification |
| :--- | :--- | :--- | :--- | :--- |
| Default weights | 0.35 | 0.25 | 0.40 | 0.83 |
| 1+ Weight | 0.44 | 0.25 | 0.40 | 0.82 |
| 1- Weight | 0.26 | 0.25 | 0.40 | 0.84 |
| 2+ Weight | 0.35 | 0.31 | 0.40 | 0.81 |
| 2- Weight | 0.35 | 0.19 | 0.40 | 0.86 |
| 3+ Weight | 0.35 | 0.25 | 0.50 | 0.87 |
| 3- Weight | 0.35 | 0.25 | 0.30 | 0.80 |

Table 6.34 Meta-algorithmic pattern system facts and considerations for the “Sensitivity Analysis” third-order meta-algorithmic pattern

| Topic | System Facts and Considerations |
| :--- | :--- |
| Pattern name | Sensitivity Analysis |
| Related patterns | Confusion Matrix for Feedback, Weighted Voting |
| Input considerations | One or more of the following should be computed: correlation matrix, confusion matrix, weightings for the generators |
| Output considerations | The primary output of this pattern is a recommendation of which generators to eliminate or combine |
| Decisioning | Decisioning is based on one or more of the following: (a) high degree of correlation, (b) anomalous behavior in the confusion matrix, and (c) high sensitivity of the weighting value |
| Scalability | All sensitivity analysis approaches are scalable, but require retraining of the system each time a new generator is added |
| Processing | As this pattern is generally associated with iterative redefining of the system architecture, processing costs are high and interrupted by system evaluation |
| Parallelism | Aside from whatever inherent parallelism is in the original meta-algorithmic patterns, this pattern is iterative and sequential |
| Statistical behavior | Correlation is itself a statistical approach. The Sensitivity Analysis pattern brings a certain statistical rigor to optimizing the system analysis based on the confusion matrix and generator weighting, as well |
| Repurposability | This is not the case for other, generally, repurposable pattern based “repurposes” their output of other patterns, such as the Weighted Confusion Matrix and Weighted Voting pattern. It can also repurpose correlation statistics that arise from testing new generators when they are considered for inclusion in other meta-algorithm approaches |
| Domain expertise | The approaches rely on no specific domain expertise |
| Best used on | Systems with a large amount of available training data and/or a large number of generators |