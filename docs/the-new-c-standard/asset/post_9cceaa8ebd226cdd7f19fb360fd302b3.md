
### Table 0.17: Main failure modes for skill-based performance. Adapted from Reason.[1168]

| Inattention | Over Attention |
| --- | --- |
| Double-capture slips | Omissions |
| Omissions following interruptions | Repetitions |
| Reduced intentionality | Reversals |
| Perceptual confusions |  |
| Interference errors |  |

- *Skill*-based errors (see Table 0.17) result from some failure in the execution and/or the storage stage of an action sequence, regardless of whether the plan which guided when was adequate to achieve its objective.

Those errors that occur during execution of an action are called *slips* and those that occur because of an error in memory are called *lapses*.

- *Mistakes* can be defined as deficiencies or failures in the judgmental and/or inferential processes involved in the selection of an objective or in the specification of the means to achieve it, irrespective of whether the actions directed by this decision-scheme run according to plan.

*Mistakes* are further *categorized* into one of two kinds—*knowledge-based* mistakes (see Table 0.18) mistakes and *rule-based* mistakes (see Table 0.19).

### Table 0.18: Main failure modes for knowledge-based performance. Adapted from Reason.[1168]

| Knowledge-based Failure Modes |
| --- |
| Selectivity |
| Workspace limitations |
| Out of sight, out of mind |
| Confirmation bias |
| Overconfidence |
| Biased reviewing |
| Illusory correlation |
| Halo effects |
| Problems with causality |
| Problems with complexity |
| Problems with delayed feed-back |
| Insufficient consideration of processes in time |
| Difficulties with exponential developments |
| Thinking in causal series not causal nets (unaware of side-effects of action) |
| Thematic vagabonding (flitting from issue to issue) |
| Encysting (lingering in small detail over topics) |

This categorization can be of use in selecting guideline recommendations. It provides a framework for matching the activities of developers against existing research data on error rates. For instance, developers would make skill-based errors while typing into an editor or using cut-and-paste to move code around.

### Table 0.19: Main failure modes for rule-based performance. Adapted from Reason.[1168]

| Misapplication of Good Rules | Application of Bad Rules |
| --- | --- |
| First exceptions | Encoding deficiencies |
| Countersigns and nosigns | Action deficiencies |
| Information overload | Wrong rules |
| Rule strength | Inelegant rules |
| General rules | Inadvisable rules |
| Redundancy |  |
| Rigidity |  |

### 16.2.7.1 Skill-based mistakes

The consequences of possible skill-based mistakes may result in a coding guideline being created. However, by their very nature these kinds of mistakes cannot be directly recommended against. For instance, mistyping of identifier spellings leads to a guideline recommendation that identifier spellings differ in more than one significant character. A guideline recommending that identifier spellings not be mistyped is pointless.

Information on instances of this kind of mistake can only come from experience. They can also depend on development environments. For instance, cut-and-paste mistakes may vary between use of line-based and GUI-based editors.

### 16.2.7.2 Rule-based mistakes

Use of rules to perform a task (a rule-based performance) does not imply that if a developer has sufficient expertise within the given area that they no longer need to expend effort thinking about it (a knowledge-based performance), only that a rule has been retrieved, from the memory, and a decision made to use it (rendering a knowledge-based performance).

The starting point for the creation of guideline recommendations intended to reduce the number of rule-based mistakes, made by developers is an extensive catalog of such mistakes. Your author knows of no such catalog. An indication of the effort needed to build such a catalog is provided by a study of subtraction mistakes, done by VanLehn.[1442] He studied the mistakes made by children in subtracting one number from another, and built a computer model that predicted many of the mistakes seen. The surprising fact, in the results, was the large number of diagnosed mistakes (134 distinct diagnoses, with 35 occurring more than once). That somebody can write a 250-page book on subtraction mistakes, and the model of procedural errors built to explain them, is an indication that the task is not trivial.

Holland, Holyoak, Nisbett, and Thagard[595] discuss the use of rules in solving problems by induction and the mistakes that can occur through different rule-based performances.

### 16.2.7.3 Knowledge-based mistakes

Mistakes that occur when people are forced to use a knowledge-based performance have two basic sources: bounded rationality and an incomplete or inaccurate mental model of the problem space.

A commonly used analogy of knowledge-based performances is that of a beam of light (working memory) that can be directed at a large canvas (the mental map of the problem). The direction of the beam is partially under the explicit control of its operator (the human conscious). There are unconscious influences pulling the beam toward certain parts of the canvas and avoiding other parts (which may, or may not, have any bearing on the solution). The contents of the canvas may be incomplete or inaccurate.

People adopt a variety of strategies, or heuristics, to overcome limitations in the cognitive resources available to them to perform a task. These heuristics appear to work well in the situations encountered in everyday human life, especially so since they are widely used by large numbers of people who can share in a common way of thinking.

Reading and writing source code is unlike everyday human experiences. Furthermore, the reasoning methods used by the non-carbon-based processor that executes software are wholly based on mathematical logic, which is only one of the many possible reasoning methods used by people (and rarely the preferred one at that).

There are several techniques for reducing the likelihood of making knowledge-based mistakes. For instance, reducing the size of the canvas that needs to be scanned and acknowledging the effects of heuristics.

### 16.2.7.4 Detecting errors

The modes of control for both skill-based and rule-based performances are feed-forward control, while the mode for knowledge-based performances is feed-back control. Thus, the detection of any skill-based or rule-based mistakes tends to occur as soon as they are made, while knowledge-based mistakes tend to be detected long after they have been made.

There have been studies looking at how people diagnose problems caused by knowledge-based mistakes.[532] However, these coding guidelines are intended to provide advice on how to reduce the number of mistakes, not how to detect them once they have been made. Enforcement of coding guidelines to ensure that violations are detected is a very important issue.

### 16.2.7.5 Error rates

There have been several studies of the quantity of errors made by people performing various tasks. It is relatively easy to obtain this information for tasks that involve the creation of something visible (e.g., written material, or of a file on a computer). Obtaining reliable error rates for information that is read and stored (or not) in people’s memory is much harder to obtain. The following error rates may be applicable to writing source code:

- Touch typists, who are performing purely data entry,[917] with no error correction 4% (per keystroke), typing nonsense words (per word) 7.5%.
- Typists using a line-oriented word processor:[1126] 3.40% of (word) errors were detected and corrected by the typist while typing, 0.95% were detected and corrected during proofreading by the typist, and 0.52% were not detected by the typist.
- Students performing calculator tasks and table lookup tasks: per multipart calculation, per table lookup, 1% to 2%.[940]

### 16.2.8 Heuristics and biases

In the early 1970s Amos Tversky, Daniel Kahneman, and other psychologists[716] performed studies, the results of which suggested people reason and make decisions in ways that systematically violate (mathematical based) rules of rationality. These studies covered a broad range of problems that might occur under quite ordinary circumstances. The results sparked the growth of a very influential research program often known as the heuristics and biases program.

There continues to be considerable debate over exactly what conclusions can be drawn from the results of these studies. Many researchers in the heuristics and biases field claim that people lack the underlying rational competence to handle a wide range of reasoning tasks, and that they exploit a collection of simple heuristics to solve problems. It is the use of these heuristics that make them prone to non-normative patterns of reasoning, or biases. This position, sometimes called the standard picture, claims that the appropriate norms for reasoning must be derived from mathematical logic, probability, and decision theory. An alternative to the standard picture is proposed by evolutionary psychology. These researchers hold that logic and probability are not the norms against which human reasoning performance should be measured.

When reasoning about source code the appropriate norm is provided by the definition of the programming language used (which invariably has a basis in at least first order predicate calculus). This is not to say that probability theory is not used during software development. For instance, a developer may choose to make use of information on commonly occurring cases (such usage is likely to be limited to frequency or probability; Bayesian analysis is rarely seen).

What do the results of the heuristics and biases research have to do with software development, and do they apply to the kind of people who work in this field? The subjects used in these studies were not, at the time of the studies, software developers. Would the same results have been obtained if software developers had been used as subjects? This question implies that developers’ cognitive processes, either through training or inherent abilities, are different from those of the subjects used in these studies. The extent to which developers are susceptible to the biases, or use the heuristics, found in these studies is unknown. Your author assumes that they are guilty until proven innocent.

Another purpose for describing these studies is to help the reader get past the idea that people exclusively apply mathematical logic and probability in problem solving.

### 16.2.8.1 Reasoning

Comprehending source code involves performing a significant amount of reasoning over a long time. People generally consider themselves to be good at reasoning. However, anybody who has ever written a program

- guideline recommendation Process
- people error rates
- typing mistakes
- Heuristics and Biases
- evolutionary psychology
- developer mental characteristics
- developer reasoning
