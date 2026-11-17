methods. While the scoring scheme formulated for the MUC conferences [306] has become popular, its failure to take singletons (i.e., one-member chains) into account motivated the development of metrics aiming to alleviate this weakness, including B3 [14], BLANC [247] and CEAF [165].

# TABLE 8.5: Comparison of Biomedical Coreference Resolution Approaches

| Approach | Proponent/System | Key ideas | Evaluation corpus | Reported performance |
|---|---|---|---|---|
| MPC | Castro et al. | salience-based scoring | MEDSTRUCT | 74-75% F1 |
| MPC | Liang & Lin | salience-based scoring | MEDSTRUCT | 78-92% F1 |
| MPC | BioAR | salience-based scoring, Centering Theory interactions | 120 MEDLINE abstracts | 61-64% F1 |
| MPC | DrugNERAr | Centering Theory | DrugNERar | 56-91% F1 |
| MPC | Gasperin & Briscoe | naive Bayes problem model | FlySlip | 68% F1 |
| MPR | Nguyen & Kim | maximum entropy ranking model | MEDCo abstracts | 80.85% success rate |
| MPR | Torii & Vijay-Briscoe | maximum entropy ranking model | 297 MEDLINE abstracts | 74% F1 |
| MCC | Yang et al. | ranking model decision trees | 100 MEDCo abstracts | 81% F1 |

Notes: MPC=mention pair classification, MPR=mention pair ranking, MCC=mention chain classification.

# 8.4.2.3 Advancing Biomedical Coreference Resolution

Biomedical coreference resolution is considered a yet unsolved text mining problem. However, various approaches employed in other domains (which remain unexplored for biomedical applications) offer potential solutions. An example is mention-chain ranking, which has been proposed for general-domain coreference resolution [235] and adapted for medicinal chemistry domain another work [17]. By representing candidate referents as chains and inducing a ranking among the instances, it combines MCC’s expressivity and MPR’s capability to capture competition between candidates. Another genre of approaches that has produced encouraging results for general-domain coreference resolution employs graph partitioning algorithms [214]. Under this approach, a document is represented as a graph whose nodes correspond to the mentions to be resolved. In a single step (i.e., without the intermediate steps of classification and ranking), these nodes are clustered by unsupervised methods, e.g., k-nearest neighbor [167] and spectral clustering [36]. Each resulting partition of nodes corresponds to a coreference chain.

Coreference resolution has applications in a number of other biomedical natural language processing tasks, including relation or event extraction [185]. In the BioNLP 2011 Shared Task, a supporting task focused on protein/gene coreference resolution [212] was organized with the aim of improving event extraction results. The levels of performance obtained by the various participating systems, however, validate that there is still plenty of room for improving the accuracy of biomedical coreference resolution methods.