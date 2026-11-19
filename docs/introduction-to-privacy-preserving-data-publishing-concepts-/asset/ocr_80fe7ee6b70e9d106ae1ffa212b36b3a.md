traditional k-anonymity with the goal of preserving the data utility.

# 6.6.1 The Anonymization Algorithm

Iyengar [123] modifies the genetic algorithm from [243]. The algorithm has two parts: choosing an attribute for subtree generalization and choosing a record for entire record suppression. The chromosome in the genetic algorithm framework is a bit string that represents the chosen generalizations. The algorithm uses the classification metric CM in Equation 4.5 (Chapter 4.2) to determine the goodness of a k-anonymous solution. Intuitively, the metric charges a penalty for each record suppressed or generalized to a group in which the record's class is not the majority class. It is based on the idea that a record having a non-majority class in a group will be classified as the majority class, which is an error because it disagrees with the record's original class. The general idea is to encode each state of generalization as a "chromosome," and data distortion into the fitness function. Then the algorithm employs the genetic evolution to converge to the fittest chromosome.

# 6.6.2 Discussion

Iyengar [123] identifies a new direction for privacy-preserving data publishing. Yet, his proposed solution has several limitations. Similar to Mondrian and Bottom-Up Generalization, the Genetic Algorithm presented in [123] can achieve only k-anonymity. It does not address the privacy threats caused by attribute linkages and does not address the high-dimensionality problem.

The major drawback of the Genetic Algorithm is its inefficiency. It requires 18 hours to transform 30K records [123]. In contrast, a TDD algorithm (Chapter 5.2.3) takes only 7 seconds to produce a comparable accuracy on the same data. The HDTDS algorithm (Chapter 6.3) takes only 30 seconds to produce even better results than the Genetic Algorithm. For large databases, Iyengar suggested running his algorithm on a sample. However, a small sampling error could mean failed protection on the entire data. The other methods presented in this chapter do not suffer from this efficiency and scalability problem.

# 6.7 Evaluation Methodology

In Part I, we have studied the four major components in privacy-preserving data publishing, namely privacy models, anonymization operations, information metrics, and anonymization algorithms. After choosing the appropriate components to address a specific privacy-preserving data publishing problem,