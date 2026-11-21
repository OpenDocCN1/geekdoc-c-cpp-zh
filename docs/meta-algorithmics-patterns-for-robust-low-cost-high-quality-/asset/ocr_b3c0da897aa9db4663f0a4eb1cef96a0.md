| Topic | System Facts and Considerations |
|---|---|
| Pattern name | Predictive Selection |
| Related patterns | Confusion Matrix and all Confusion Matrix-incorporating patterns; Predictive Selection with Secondary Engines and other hybridized Predictive Selection patterns; Regional Optimization (Extended Predictive Selection) and other extended (e.g., recursive) Predictive-Selection-based patterns |
| Input considerations | During run-time phase, categories and algorithm category-scoring information must be loaded along with the content |
| Output considerations | Output is straightforward since only a single generator is selected |
| Decisoning | As opposed to the “Voting” and “Tessellation and Recombination” patterns, the “Predictive Selection” pattern is aimed at using only one generator’s output for each sample to be analyzed |
| Scalability | Scalability is linear with the number of generators during the training phase, and limited only by the performance of the generator chosen during the run-time phase. Under most conditions, no additional ground truthing is needed when new generators are introduced |
| Processing | Since only one generator is used during the run-time phase, the processing time is minimized, but it is also more likely to give errors in the output |
| Parallelism | Whatever parallelism can be garnered must come from the parallelism integral to the generator selected. In terms of processing the algorithm, system, or engine, the process has no innate parallelism |
| Statistical behavior | The scoring algorithm selects the best generator to use. Optimum scoring algorithms provide different relative rankings among the generators for different categories |
| Repurposability | The Predictive Selection algorithm is the front end to a number of composite, or hybrid, meta-algorithm patterns, and so is highly repurpousable |
| Domain expertise | Considerable domain expertise is often required to design the predictive scoring metric(s) and approach |
| Best used on | Problems involving a plurality of quite different generators, one or more of which is useful on a wide variety of inputs |

we obtain a set of data primitives larger than the set produced by an individual algorithm. For instance, if two segmentation algorithms give two different assessments for a region, the primitive (atomic) regions in this case will be: the common (overlapped) subregions, additional subregions from segmenter 1, and additional subregions from segmenter 2. Hence, we end up with a number of regions greater than that produced by either individual segmentation algorithm.

The second part of the pattern is the recombination, where a merging algorithm considers the fully tessellated primitive output data and merges primitive outputs into larger-grained output. This would be selecting the desired king from the discard pile and creating a better five card hand, the larger-grained output in our analogy. One challenge in implementing the Tessellation and Recombination pattern is in defining the atomic elements produced by the tessellation, and the clusters produced by the recombination. These intermediate data heavily depend on