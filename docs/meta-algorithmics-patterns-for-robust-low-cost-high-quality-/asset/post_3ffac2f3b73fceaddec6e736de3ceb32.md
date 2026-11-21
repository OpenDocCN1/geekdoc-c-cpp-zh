
## 6.3.3 Tessellation and Recombination with Expert Decisioner

Several second-order meta-algorithmic patterns are based on the combination of a first-order meta-algorithm pattern with another decision-making process when the system confidence in the first-order pattern is low. Tessellation and Recombination with Expert Decisioner, Predictive Selection with Secondary Engines, and Single Engine with Required Precision are three such patterns. All three are built on first-order meta-algorithms: Tessellation and Recombination, Predictive Selection, and Sequential Try, respectively.

The Tessellation and Recombination with Expert Decisioner diagram is shown in Figure 6.10. Most of the diagram shares its architecture in common with the earlier Tessellation and Recombination pattern (see Section 6.2.5). The additional elements in the schematic are outlined with dashed borders, and are the two locations where the expert decisioner elements may be added. The first of these converts the tessellated elements “A, B, C, D, E, F, G, H” into partially recombined elements “I, C, J, K” guided by the expert decisioner. A simple example of such an expert decisioner is as follows. Suppose two OCR engines provide the following two outputs, representing the words in a particular sentence:

- 1. A com monkey stone material
- 2. A common key stonemate rial.

The tessellation of these two sentence representations involves creating the smallest atomic units possible, accounting for any and all breaks between words in the set of sentences:

> A com mon key stone mate rial.

The expert decisioner may be, in this case, an English language dictionary that looks for all terms in the tessellated set that are in the dictionary. This set, where proper nouns are capitalized, is:

> A com common monkey key keystone stone Stonemate mate material

### Table 6.19 Meta-algorithmic pattern system facts and considerations for the “Confusion Matrix with Output Space Transformation (Probability Space Transformation)” second-order meta-algorithmic pattern

| Topic | System Facts and Considerations |
| :--- | :--- |
| Pattern name | Confusion Matrix with Output Space Transformation (Probability Space Transformation) |
| Related patterns | Confusion Matrix and Weighted Confusion Matrix, Majority Voting or Weighted Confusion Matrix, Best Engine with Absolute Confidence or Weighted Confusion Matrix, Confusion Matrix for Feedback |
| Input considerations | The individual classifiers must provide, at minimum, ranked preferences for their classification, and the system architect may need to provide his own set of probabilities if only a ranking is provided, as with the Confusion Matrix pattern |
| Output considerations | The key to this pattern is transforming the probabilities of one or more classifier outputs to provide better overall system accuracy (training phase only). Run-time output as for the Confusion Matrix pattern |
| Decisioning | The maximum sum of scores identifies the class. While the maximum sum of scores changes with probability space transformation, optimizing this transformation only affects the training phase |
| Scalability | Adding new classifiers or classes requires classifier-specific training, and reconsideration of probability space transformation. This is order N^2 and thus scales poorly |
| Processing | Since each classifier is used for the generation of the output probabilities matrix, the processing costs are high. The transformation costs during run-time are trivial |
| Parallelism | The classifiers may be processed in parallel |
| Statistical behavior | The base Confusion Matrix approach has high flexibility due to both probability matrix and weighting generation. The ability to transform probability spaces adds even further flexibility |
| Repurposability | The pattern is somewhat repurposable if one or more of the classifiers must be removed (e.g., for cost reasons), although the probability space transformations may need to be reoptimized |
| Domain expertise | Because of the unambiguous nature of the decision process, significant domain expertise is generally not required. The final output transformation approach and coefficients are determined based on maximizing accuracy on the training data |
| Best used on | Classification systems of all types |

The expert decisioner then provides an overall weight for each of the possible recombined sentences, which are captured in Table 6.20.

As shown in Table 6.20, there are two 100% scores, “A common key stone material” and “A common keystone material.” The traditional “recombination” then proceeds. Effectively, this block decides between “key stone” and “keystone,” which is an easy decision since both OCR engines provide a break (i.e., a “space” character) between “key” and “stone,” making the final output:

A common key stone material

![](img/d287117231c28448f19c5a04242ad440_218_0.png)

### Table 6.20 Possible recombined sentences from the tessellated string “A com mon key stone mate rial”

| Recombined Sentence Candidate | Weight |
| :--- | :--- |
| A com monkey stone material | 95.0 |
| A com monkey Stonemate rial | 70.0 |
| A com monkey stone mate rial | 78.3 |
| A common key stone material | 100.0 |
| A common key Stonemate rial | 70.0 |
| A common key stone material | 83.3 |
| A common keystone mate rial | 100.0 |
| A common keystone material | 80.0 |
| A common keystone mate rial | 80.0 |

In Figure 6.10, it is shown that the “expert decisioner” may also occur after the traditional “recombination” operation. If this approach is used, then the expert decisioner will only operate on the following tessellated set, since the “recombination” block has eliminated “keystone” as a possible tessellated element.

A com common monkey key stone Stonemate mate material

Following the approach of Table 6.20, then, the only 100.0 score is obtained for “A common key stone material.”

The system facts and considerations for the Tessellation and Recombination with Expert Decisioner pattern are given in Table 6.21.

## 6.3.4 Predictive Selection with Secondary Engines

The second of the combinational second-order meta-algorithmic patterns is the Predictive Selection with Secondary Engines pattern. For this pattern, the training—or “statistical learning”—phase is identical to the Predictive Selection pattern (Section 6.2.4), and so is not

### Table 6.21 Meta-algorithmic pattern system facts and considerations for the “Tessellation and Recombination with Expert Decisioner” second-order meta-algorithmic pattern

| Topic | System Facts and Considerations |
| :--- | :--- |
| Pattern name | Tessellation and Recombination with Expert Decisioner |
| Related patterns | Tessellation and Recombination, Expert Feedback (which uses expert rules to dictate learning through feedback) |
| Input considerations | No special requirements |
| Output considerations | The rules for recombination can be guided by expertise, for example, intelligent look-up tables—such as dictionaries for text or speech—and object lists for images |
| Decisioning | Expert domain knowledge is required for the recombination |
| Scalability | Same as for Tessellation and Recombination (Section 6.2.5) |
| Processing | Processing costs increase as the number of generators increases, since each is used during tessellation |
| Parallelism | Parallelism can occur at the generator level. It is therefore up to the individual generator to provide parallelism (the pattern does not) |
| Statistical behavior | The combination can be guided by domain-specific statistics, as shown in Table 6.20 |
| Repurposability | Because the recombination is generally domain-specific, the pattern is not highly repurposeable |
| Domain expertise | The pattern generally requires little domain expertise. The recombination, especially the expert decisioner, requires a considerable amount of domain expertise |
| Best used on | Complicated problem spaces, especially those in which the number of possible outputs is similar to or greater than the number of generators. Mature problem spaces are highly amenable to expert decisioning |
