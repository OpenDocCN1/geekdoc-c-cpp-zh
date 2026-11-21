to either guide partitioning decisions or even allow performance estimation at an abstract level.

# 11.3.4 Summary – short literature review

The three-stage process outlined above can provide elegant closed-form solutions that can guide the design of both parallel software and hardware. It is not uncommon in DLT literature to encounter optimal arrangement theorems where the authors derive the optimal hardware configuration in regard to the examined application or setting [54,57]. These typically come in the form of how to pair communication and computation resources.

However, this three-stage process is not rigid. It is possible that the outcome of the modeling and communication configuration phases does not allow the derivation of analytical solutions. In such cases, researchers have resorted to linear programming [12,28], genetic algorithms [11], or other heuristics [37] in order to get the desired partitioning and operations schedules.

Fig. 11.13 puts into perspective samples of DLT domain publications, relative to the design choices outlined above.

Recent research efforts have focused, apart from the ever growing set of applications targeted, on the following key areas:

+   (a) **Non-linear cost functions:** A number of applications, including classical problems such as, e.g., matrix multiplication or sorting, do not conform to a linear or an affine cost model. Expanding the DLT framework to cover these cases can significantly enhance the impact of the methodology.

+   (b) **Multiple load-originating nodes:** A typical characteristic in networking, but also in parallel file systems, is that data may reside in disjoint nodes. Taking into account this platform characteristic changes significantly how load distribution should be conducted, which is a very significant performance parameter.

+   (c) **Processing of multiple loads:** Computing clouds and high-performance computing facilities employ job queues in order to perform long-term scheduling. Processing multiple loads is a different problem than processing a single one, needing to take into consideration, among other things, resource consumption and node release times, i.e., when machines become free to process something new.

Beaumont et al. have shown in [19] that non-linear cost functions present a problem for parallel execution, especially in the context of a map-reduce pattern. The reduction phase, which is typically less amenable to parallelization than mapping, can negate any gains that the parallel execution of the mapping phase may yield. Beaumont et al. show that problems can be overcome by replicating data, e.g., sending “augmented” datasets to the compute nodes. This effectively shifts the burden from computation to communication.

One of the first breakthroughs came from Hung and Robertazzi [35], who were able to use quadratic and power-of-x computational cost models for multi- and single-