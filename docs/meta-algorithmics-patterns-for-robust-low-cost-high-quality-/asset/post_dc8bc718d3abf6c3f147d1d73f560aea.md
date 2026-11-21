
![](img/d287117231c28448f19c5a04242ad440_224_0.png)

Figure 6.13 Majority Voting or Weighted Confusion Matrix (second-order meta-algorithmic pattern). If, and once, a majority is achieved, the decision output of the majority is accepted. Otherwise, the Weighted Confusion Matrix pattern is followed. The output blocks of the generators may need to be recalculated (dashed boxes) if the output in the Majority Voting portion of the pattern has not provided a weighted output probabilities matrix (WOPM). The output of the WOPM is the decision of the combinatorial pattern

Table 6.24 Meta-algorithmic pattern system facts and considerations for the “Majority Voting or Weighted Confusion Matrix” second-order meta-algorithmic pattern

| Topic | System Facts and Considerations |
| :--- | :--- |
| Pattern name | Majority Voting or Weighted Confusion Matrix |
| Related patterns | Confusion Matrix, Weighted Confusion Matrix, Majority Voting or Best Engine, Best Engine with Absolute Confidence or Weighted Confusion Matrix, Best Engine with Feedback |
| Input considerations | No special considerations, except that generally this works better with a relatively large number of inputs, since the voting output is so discrete |
| Output considerations | Majority Voting provides only a single output, whereas Weighted Confusion Matrix provides probabilities, and uses for deciding, the weighted output probabilities matrix (WOPM). Generators that provide a WOPM automatically are therefore preferable. |
| Decisioning | Majority Voting shows nonparametric consensus, while the Weighted Confusion Matrix shows parametric consensus |
| Scalability | Readily scalable, although an odd number of generators is preferable |
| Processing | Performing the Majority Voting first can provide reduced processing if not all generators are processed in parallel. See text for details |
| Parallelism | Processing of all generators can be performed in parallel |
| Statistical behavior | The Majority Voting subpattern eschews statistics for raw vote counts. If no majority is achieved, then the Weighted Confusion Matrix and its already-described statistical behavior govern the output |
| Repurposability | The Majority Voting approach can be used as a front end to many hybrid systems |
| Domain expertise | Majority Voting and (Weighted) Confusion Matrix operations require no special domain expertise |
| Best used on | Systems with binary or other simplified output, systems with a large number of available generators |

determines if a majority of the generators agrees on their decision, using the same approaches described in Section 6.3.6. If a majority is achieved, their decision is the output of the pattern and there is no additional processing. If not, we use the output of the Best Engine (i.e., the engine with the overall best accuracy on the training set) (Figure 6.14).

This pattern is well suited to systems in which a large set of generators, each of which can be processed very quickly, is available. Since both parts of the pattern require simple voting for only one output among many, each generator may be replaced by a simplified form, akin to a “constrained substitute” (see Section 6.2.2), of itself. As usual, the introduction of this pattern concludes with the system facts and considerations (Table 6.25).

## 6.3.8 Best Engine with Differential Confidence or Second Best Engine

How do we know that we have made the right choice at the end of any meta-algorithmic pattern? This is a fundamental question, especially inasmuch as meta-algorithmic patterns are designed with being able to treat generators, especially engines (i.e., generators that produce both data and a classification), as black boxes. In so doing, the focus of the meta-algorithmic patterns is on the input and output. One crucial element of the output, as introduced with

![](img/d287117231c28448f19c5a04242ad440_226_0.png)

**Figure 6.14** Majority Voting or Best Engine (second-order meta-algorithmic pattern). If a majority is achieved, the decision output of the majority is immediately accepted. Otherwise, the output of the best engine is selected

the OPM (see Section 6.3.1), is the confidence the engine reports for its output choice. The confidence is the maximum value in the column corresponding to a given engine (or classifier) in the OPM. This confidence value is computed for each engine in the overall system. If the best engine is highly confident in its output classification, it is concomitantly more likely to have the highest confidence amongst all of the engines. This fact is the basis of the combinatorial pattern described in this section; namely, the “Best Engine With Differential Confidence or Second Best Engine” pattern (Figure 6.15).

In this pattern, the counterintuitive notion of selecting the Second Best Engine by default is employed. Here, the Best Engine is used whenever it has a higher confidence, \(C_1\), in its output than the maximum confidence of any of the other engines, designated \(C_{others}\). How much higher is determined by the value of the threshold, shown in the decision diamond in Figure 6.15. This threshold value is determined during the training phase, preferably on a set of (validation) samples distinct from the samples used to compute the engine accuracies. When

| Topic | System Facts and Considerations |
| :--- | :--- |
| Pattern name | Majority Voting or Best Engine |
| Related patterns | Majority Voting or Weighted Confusion Matrix, Best Engine with Differential Confidence or Second Best Engine, Best Engine with Absolute Confidence or Weighted Confusion Matrix |
| Input considerations | Majority Voting generally this works better with a relatively large amount of input, since the voting output is so discrete |
| Output considerations | Majority Voting and Best Single Engine provide a single decision |
| Deciding | Both Majority Voting and Best Single Engine provide nonparametric consensus |
| Scalability | Readily scalable, although an odd number of generators is preferable |
| Processing | Performing the Majority Voting first can provide reduced processing if not all generators are processed in parallel. See Section 6.3.6 for details |
| Parallelism | Processing of all generators can be performed in parallel |
| Statistical behavior | Simple decisions are involved in this pattern |
| Repurposability | The Majority Voting approach can be used as a front end to many hybrid systems |
| Domain expertise | Majority Voting and selecting the Best Engine operations require no special domain expertise |
| Best used on | Systems with binary or other simplified output, systems with a large number of available generators, systems in which consensus is preferred |

![](img/d287117231c28448f19c5a04242ad440_227_0.png)

Figure 6.15 Best Engine with Differential Confidence or Second Best Engine (second-order meta-algorithmic pattern). The Best Engine is the engine with the overall highest accuracy (among all classes, or among all engines for classification they report). The rest of the engines are ranked using the same metric. If the best engine is differentially more confident (by a minimum of the threshold value) in its output than the rest of the engines, it is chosen. If not, the Second Best Engine is chosen

Table 6.26 Results for different values of \((C_1 - C_{others})\) in a test of document classification, related to the work in Simske, Wright, and Sturgill (2006). Note that the overall accuracy of the Best Engine was 0.877; the overall accuracy of the Second Best Engine was 0.858; and the overall accuracy of the Best Engine with Differential Confidence or Second Best Engine, when the threshold is 0.10 (column 4) is 0.882. This is a decrease in error rate from 0.123 to 0.118, or 4.1%

| \((C_1 - C_{others})\) Range | [1] Best Engine Accuracy | [2] Second Best Engine Accuracy | Selection | Percentage of Samples in this Range |
|---|---|---|---|---|
| \(\ge\)0.30 | 0.999 | 0.843 | [1] | 0.002 |
| 0.25-0.30 | 0.998 | 0.845 | [1] | 0.034 |
| 0.20-0.25 | 0.985 | 0.877 | [1] | 0.089 |
| 0.15-0.20 | 0.943 | 0.908 | [1] | 0.133 |
| 0.10-0.15 | 0.928 | 0.909 | [1] | 0.219 |
| 0.05-0.10 | 0.912 | 0.915 | [2] | 0.231 |
| <0.05 | 0.869 | 0.887 | [2] | 0.246 |

\((C_1 - C_{others}) \le\) threshold, however, we choose the Second Best Engine. Since threshold is generally greater than 0.0, this means on a number of occasions, we will choose the Second Best Engine. This approach works if the Best Engine is more accurate when \((C_1 - C_{others}) >\) threshold and/or the Second Best Engine performs better than the Best Engine when \((C_1 - C_{others}) \le\) threshold. This is often the case, as shown for data from a document classification task in Table 6.26.

As Table 6.26 illustrates, this is a meta-algorithmic pattern that requires direct evaluation of the OPM before deciding (a) whether to use it, and (b) what threshold to use.

This pattern is well suited to slight variations, based on the nature of the data and the willingness/ability of the system architect to thoroughly analyze the training data before recommending deployment settings. In fact, for the same data set as used for Table 6.26 (Simske, Wright, and Sturgill, 2006), we had initially investigated the related “Best Engine with Absolute Confidence or Second Best Engine” pattern (diagram not provided, but obvious from context), for which we did not obtain as consistently predictive results as when using the approach in Table 6.26 (the meta-algorithmic accuracy, of 0.874, was actually less than that of the Best Engine). There is actually a family of five alternatives to the “Best Engine with Differential Confidence or Second Best Engine” approach that should be investigated by the meta-algorithmic system architect before settling on the specifics of this pattern. They are:

- 1. Best Engine with Absolute Confidence or Second Best Engine
- 2. Second Best Engine with Differential Confidence or Best Engine
- 3. Second Best Engine with Absolute Confidence or Best Engine
- 4. For \(N = 1, ..., N_{engines}\), \(N\)th Best Engine with Absolute Confidence
- 5. For \(N = 1, ..., N_{engines}\), \(N\)th Best Engine with Differential Confidence

For (1), we replace the equation “\((C_1 - C_{others}) >\) threshold” in Figure 6.15 with the simpler equation “\(C_1 >\) threshold.” For (2) and (3) we change out the role of the Best Engine in the root pattern (Best Engine with Differential Confidence or Second Best Engine) with that of
