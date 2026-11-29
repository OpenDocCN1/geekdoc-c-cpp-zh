

![](img/6ea6e31db55f4232776e312caa41a33e_1360_0.png)

图 1707.1: 受试者对先前见过包含不同数量思想单元的句子的信心水平。根据 Bransford 和 Franks。[133]

Romulus, the legendary founder of Rome, took the women of the Sabine by force.

- 1 (took, Romulus, women, by force)
- 2 (found, Romulus, Rome)
- 3 (legendary, Romulus)
- 4 (Sabine, women)

![](img/6ea6e31db55f4232776e312caa41a33e_1360_1.png)

Cleopatra's downfall lay in her foolish trust in the fickle political figures of the Roman world.

- 1 (because, α, β)
- 2 α → (tell down, Cleopatra)
- 3 β → (trust, Cleopatra, figures)
- 4 (foolish, trust)
- 5 (fickle, figures)
- 6 (political, figures)
- 7 (part of, figures, world)
- 8 (Roman, world)

![](img/6ea6e31db55f4232776e312caa41a33e_1360_2.png)

图 1707.2: 两个句子，一个包含四个命题，另一个包含八个命题，及其命题分析。根据 Kintsch 和 Keenan。[136]

![](img/6ea6e31db55f4232776e312caa41a33e_1360_3.png)

图 1707.3: 包含不同数量命题的句子的阅读时间（秒）和回忆时间（直线表示阅读 t = 6.37 + .94P_pres 和回忆 t = 5.53 + 1.48P_rec 的最小二乘拟合）。改编自 Kintsch 和 Keenan。[136]

Developers are often told to break up a complex statement or expression into several simpler ones. However, in many cases the quantity of interest is the comprehension cost of all of the code (it is possible that in some cases readers may only need to comprehend a subset of the simpler statements). It is therefore necessary to ask whether reader comprehension effort is minimized by having a single complex statement or having several simpler statements? While it is not yet possible to answer this question, some of the issues are known and the following subsection discusses the integration of information between related sentences.

## 在句子之间整合信息

This subsection discusses people's performance in integrating information between (or across) sentences they have read. Developers need to integrate information from different source code statements, to obtain a higher-level view of a program's behavior. It is assumed that the main factors affecting the performance of a reader of prose sentences are also the main factors that affect the performance of readers of source code statements. The factors are working memory and the processing performed on the information it contains (see Just and Carpenter[708] for a capacity theory of comprehension).

The relative order in which a developer may write many statements is dictated by dependencies between the operands they contain. However, there is often a degree of flexibility in the absolute order in which they occur. For instance, some developers initialize all locally declared objects at the start of a function, while others initialize them close to where they are used.

Although various theories of text comprehension have been proposed,[708,744] it is not yet possible to give reliable answers to detailed questions. For instance, in the following three assignments, would moving the assignment to x after the assignment to y reduce the cognitive effort needed to comprehend the value of the expression assigned to z?

```
1 x = ex_1 + ex_2; /* Could be reordered to follow assignment to y. */
2 y = complicated_expression; /* Contains no dependencies on previous statement. */
3 z = y + ex_1;
```

Optimizing statement ordering, in those cases where some flexibility is available, to minimize reader cognitive effort when integrating information between statements requires that the relationships between all statements within a function be taken into account. For instance, ex_2 may also appear prior to the assignment to x and there may be a greater benefit to this assignment appearing close to this usage, rather than close to the assignment to z.

Because there is no method of measuring adherence, no guideline recommendation, dealing with statement ordering, is given here.

A study by Daneman and Carpenter[317] investigated the connection between various measures of subjects' working memory span and their performance on a reading comprehension task. The two measures of working memory used were the reading span and word span. In the reading span test subjects have to read, out loud, sequences of sentences while remembering the last word of each sentence, which have to be recalled at the end of the sequence. The number of sentences in each sequence is increased until subjects are unable to successfully recall all the last words. The word span measure is a variant of the digit span test discussed elsewhere, using words rather than digits.

In the Daneman and Carpenter study the reading comprehension task involved subjects reading a narrative passage containing approximately 140 words and then answering questions about facts and events described in the passage. Various passages were constructed, where the distance between information needed to answer some of the questions was varied. For instance, the final sentence of the passage contained a pronoun (e.g., she, he, him, or it) that referred to a noun occurring in a previous sentence. Different passages contained the referenced noun in either the second, third, fourth, fifth, sixth, or seventh sentence before the last sentence.

In the excerpt: “... river clearing ... The proceedings were delayed because the leopard had not shown up yet. There was much speculation as to the reason for this midnight alarm. Finally he arrived and the meeting could commence.” the question “Who finally arrived?” refers to information contained in the last and third to last sentence. The question “Where was the meeting held?” requires the recall of a fact.

![](img/6ea6e31db55f4232776e312caa41a33e_1362_0.png)

Figure 1707.4: Percentage of correct subject responses to the pronoun reference questions as a function of the number of sentences between the pronoun and the referent noun. Plotted lines are various subject reading spans. Adapted from Daneman and Carpenter.[317]

The results showed that there was little correlation between a subject's performance in the word span test and the reading comprehension test. However, there was a strong correlation between their performance in the reading span test and the reading comprehension test (see Figure 1707.4). A similar pattern of results was obtained when the task involved listening, rather than reading. A second experiment included controls to ensure that subjects processed the sentences in the reading span test (rather than simply looking for and remembering the last word) and that differences in rate of reading were not a factor. The pattern of results was unchanged. A study by Turner and Engle[1404] found that having subjects verify simple arithmetic identities, rather than a reading comprehension test, did not alter the results. However, altering the difficulty of the background task (e.g., using sentences that required more effort to comprehend) reduced performance.

The difference between word span and reading span as measures of working memory is that the first is purely a measure of memory usage while the second also involves processing information (the extent to which processing information consumes, interferes with, or competes with working memory resources is a hotly debated issue). Comprehension of prose involves integrating information within and between sentences. Other studies have found that reading span correlates with performance in a number of other tasks, including:

- A study by Daneman and Carpenter[318] investigated subjects' performance in integrating information within a single sentence and across two sentences. For instance, there is a difference in comprehension performance between the sentence “There is a sewer near our home who makes terrific suits” (this is an example of what is known as a garden path sentence) and “There is a sewer near our home. He makes terrific suits?”

- The results (see Figure 1707.5) show that a sentence boundary can affect comprehension performance. It was proposed that this difference in performance was caused by readers purging any verbatim information they held, in working memory, about a sentence on reaching its end. The availability of previously read words, in the single sentence case, making it easier to change the interpretation made on the basis of what has already been read.

- There are a number of structural components involved in the reading of prose. For instance, at the microstructure level words are formed from character sequences and syntactic processing of words occurs, while at the macrostructure level information has to be integrated across sentences and the narrative has to be followed. A study by Graesser, Hoffman, and Clark[520] found that (1) more cognitive resources are allocated to macrostructure than microstructure processing, (2) differences in reading speed could be attributed to different rates of microstructure processing, and (3) variations in reader goals affect the rate at which the macrostructure is processed.

- A study by Glanzer, Fischer, and Dorfman[504] investigated the effects an interruption had on subjects

