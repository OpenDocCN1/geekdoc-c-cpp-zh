# 6.4.7 Generalized Hybridization

The Generalized Hybridization pattern is used to optimize the combination and sequence of first- and second-order meta-algorithmic patterns for a given—generally large—problem space. Like the Regional Optimization pattern, it compares more than one meta-algorithmic pattern for an optimally performing system. Prior to the training phase, the system architect decides which meta-algorithmic patterns are to be considered for the deployed system. During the training phase (Figure 6.23), then, the correct data and data structures to support the set of meta-algorithmic patterns are generated. During deployment, some or all of the content is assigned to the one or more meta-algorithmic pattern pipelines.

Examples of hybridized meta-algorithmics include many of the second-order patterns: Predictive Selection with Secondary Engines, Majority Voting or Weighted Confusion Matrix, Majority Voting or Best Engine, Best Engine with Differential Confidence or Second Best

# Table 6.36 “Generalized Hybridization” third-order meta-algorithmic pattern system facts and considerations

| Topic | System Facts and Considerations |
| :--- | :--- |
| Pattern name | Generalized Hybridization |
| Related patterns | Regional Optimization, Predictive Selection with Secondary Engines, Single Engine with Required Precision, Majority Voting or Weighted Confusion Matrix, Majority Voting or Best Engine, Best Engine with Differential Confidence or Second Best Engine, Best Engine with Absolute Confidence or Weighted Confusion Matrix |
| Input considerations | Input data and data structures for all potential first- and second-order patterns to be considered must be generated as part of the input |
| Output considerations | Output is provided at each stage of the hybridized pattern, affording multiple opportunities for voting strategies in the pipelines |
| Decisioning | Decisioning is based on whether a logical OR or a logical AND is chosen for the hybridization. With the logical OR, a certain quality metric must be achieved. With the logical AND, voting schemes in their variety are used |
| Scalability | A high degree of flexibility and robustness to input is possible with more complicated hybridized patterns, which offers some advantages for scalability to changes in input |
| Processing | Processing costs are high for this pattern, typically the highest of any meta-algorithmic pattern described |
| Parallelism | Individual meta-algorithmic patterns within logical AND patterns can be run in parallel |
| Statistical behavior | Logical OR approaches are based on comparison with a threshold, while logical AND patterns are based on voting or weighted voting |
| Repurposability | This pattern tends to provide a deployment architecture tightly coupled to the input, meaning its architecture is not generally repurposable |
| Domain expertise | A high degree of domain expertise may be required upfront to decide which meta-algorithmic patterns should be chosen, and when logical OR and logical AND should be used |
| Best used on | Highly complex systems in which the interactions among the generators is not accurately captured by a simple meta-algorithmic pattern |