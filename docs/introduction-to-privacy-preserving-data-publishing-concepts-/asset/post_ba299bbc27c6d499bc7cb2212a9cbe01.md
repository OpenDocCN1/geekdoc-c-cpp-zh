
# List of Tables

| Table | Title | Page |
|-------|-------|------|
| 7.4 | The similarity of two cluster structures | 119 |
| 7.5 | The F-measure computed from Table 7.4 | 120 |
| 7.6 | Matrix(C) of clusters {1, 2, 3} and {4, 5} | 121 |
| 7.7 | Matrix(Cg) of clusters {1, 2, 3} and {3, 4, 5} | 121 |
| 7.8 | Match Point table for Matrix(C) and Matrix(Cg) | 121 |
| 8.1 | Multiple views publishing: T1 | 132 |
| 8.2 | Multiple views publishing: T2 | 132 |
| 8.3 | Multiple views publishing: the join of T1 and T2 | 132 |
| 8.4 | Raw data table T | 134 |
| 8.5 | View V1 = Pi Name, Job(T) | 134 |
| 8.6 | View V2 = Pi Job, Disease(T) | 134 |
| 8.7 | View V3 = Pi Name, Age>=45(T) | 134 |
| 8.8 | View V4 = Pi Name, Age<55(T) | 134 |
| 8.9 | View V5 = Pi Name, 40<Age<55(T) | 134 |
| 8.10 | Raw data table R for illustrating privacy threats caused by functional dependency | 137 |
| 8.11 | View V2 = Pi Name, Doctor(R) | 137 |
| 8.12 | View V3 = Pi Doctor, Disease(R) | 137 |
| 8.13 | Raw patient table | 138 |
| 8.14 | (2,3)-diverse patient table | 138 |
| 8.15 | Salary marginal | 139 |
| 8.16 | Zip code/disease marginal | 139 |
| 8.17 | Zip code/salary marginal | 140 |
| 9.1 | Raw data table T1 | 144 |
| 9.2 | Raw data table T2 | 144 |
| 9.3 | The join of T1 and T2 | 145 |
| 9.4 | The patient data (T1) | 148 |
| 9.5 | The medical test data (T2) | 149 |
| 10.1 | Continuous data publishing: 2-diverse T1 | 162 |
| 10.2 | Continuous data publishing: 2-diverse T2 after an insertion to T1 | 162 |
| 10.3 | Continuous data publishing: 2-diverse T2 after a deletion from and an insertion to T1 | 163 |
| 10.4 | 5-anonymized R1 | 166 |
| 10.5 | 5-anonymized R2 | 166 |
| 10.6 | Types of correspondence attacks | 170 |
| 10.7 | Raw data T1 | 182 |
| 10.8 | 2-anonymous and 2-diverse R1 | 182 |
| 10.9 | Raw data T3 | 184 |
| 10.10 | 2-anonymous and 2-diverse R2 | 184 |
| 10.11 | R2 by counterfeited generalization | 185 |
| 10.12 | Auxiliary table | 185 |
| 10.13 | Voter registration list (RL) | 186 |
| 10.14 | Raw data (T) | 188 |
| 10.15 | Published tables T* satisfying 3-invariance | 189 |
| 11.1 | Raw tables | 197 |
| 11.2 | Anonymous tables, illustrating a selfish Party A | 211 |
| 12.1 | Node 0 | 224 |
| 12.2 | Node 1 | 224 |
| 12.3 | Node 2 | 224 |
| 12.4 | Node 3 | 224 |
| 12.5 | Union of the generalized data | 225 |
| 13.1 | D, k = 2, p = 2, h = 0.8 | 236 |
| 13.2 | Example of band matrix: original data | 245 |
| 13.3 | Example of band matrix: re-organized data | 245 |
| 13.4 | Example of band matrix: anonymized data | 245 |
| 13.5 | Original database | 253 |
| 13.6 | Generalized 2-anonymous database | 253 |
| 13.7 | Summary of approaches | 258 |
| 14.1 | Raw trajectory and health data | 263 |
| 14.2 | Traditional 2-anonymous data | 263 |
| 14.3 | Anonymous data with L = 2, K = 2, C = 50% | 264 |
| 14.4 | Counter example for monotonic property | 270 |
| 14.5 | Initial Score | 273 |
| 14.6 | Score after suppressing c4 | 275 |
| 14.7 | Raw moving object database D | 284 |
| 14.8 | A 2-anonymity scheme of D that is not safe | 284 |
| 14.9 | Extreme union over Table 14.7 | 286 |
| 14.10 | Symmetric anonymization over Table 14.7 | 286 |
| 14.11 | Equivalence classes produced by extreme union and symmetric union over Table 14.7 | 287 |
| 17.1 | Interactive query model: original examination data | 314 |
| 17.2 | Interactive query model: after adding one new record | 314 |
| 17.3 | 3-anonymous patient data | 316 |

# List of Algorithms

| Algorithm | Title | Page |
|-----------|-------|------|
| 6.3.1 | High-Dimensional Top-Down Specialization (HDTDS) | 82 |
| 6.5.2 | Bottom-Up Generalization | 92 |
| 6.5.3 | Bottom-Up Generalization | 93 |
| 7.2.4 | Top-Down Refinement (TDR) | 116 |
| 9.3.5 | Top-Down Specialization for Sequential Anonymization (TDS4SA) | 154 |
| 10.2.6 | BCF-Anonymizer | 179 |
| 11.2.7 | PPMashup for Party A (Same as Party B) in Semi-Honest Model | 205 |
| 11.2.8 | PPMashup for Every Party in Malicious Model | 217 |
| 13.2.9 | The Greedy Algorithm | 238 |
| 13.2.10 | Identifying Minimal Moles | 239 |
| 13.4.11 | Apriori-Based Anonymization | 249 |
| 13.5.12 | Top-Down, Local Partitioning Algorithm | 254 |
| 14.2.13 | MVS Generator | 271 |
| 14.2.14 | Trajectory Data Anonymizer | 273 |

# Preface

# Organization of the Book

The book has four parts. Part I discusses the fundamentals of privacy-preserving data publishing. Part II presents anonymization methods for preserving information utility for some specific data mining tasks. The data publishing scenarios discussed in Part I and Part II assume publishing a single data release from one data holder. In real-life data publishing, the scenario is more complicated. For example, the same data may be published several times. Each time, the data is anonymized differently for different purposes, or the data is published incrementally as new data are collected. Part III discusses the privacy issues, privacy models, and anonymization methods for these more realistic, yet more challenging, data publishing scenarios. All works discussed in the first three parts focus on anonymizing relational data. What about other types of data? Recent studies have shown that publishing transaction data, trajectory data, social networks data, and textual data may also result in privacy threats and sensitive information leakages. Part IV studies the privacy threats, privacy models, and anonymization methods for these complex data.

# Part I: The Fundamentals

Chapter 1 provides an introduction to privacy-preserving data publishing. Motivated by the advancement of data collection and information sharing technologies, there is a clear demand for information sharing and data publication without compromising the individual privacy in the published data. This leads to the development of the research topic, privacy-preserving data publishing, discussed in this book. We define some desirable requirements and properties of privacy-preserving data publishing, followed by a general discussion on other closely related research topics.

Chapter 2 explains various types of attacks that can be performed on the published data, and the corresponding privacy models proposed for preventing such attacks. The privacy models are systematically grouped by their attack models. Industrial practitioners can use the privacy models discussed in the chapter to estimate the degree of privacy risks on their shared data. Researchers in the field of privacy protection may find this chapter as a handy reference.
