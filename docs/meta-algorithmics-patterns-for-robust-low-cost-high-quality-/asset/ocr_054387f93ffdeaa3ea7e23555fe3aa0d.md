Collecting this training data, however, is often expensive. Additionally, in many cases, the ground truth may be collected with a specific type of intelligent system design in mind. This may render the collected ground truth less valuable than other types of ground truth.

Meta-algorithms are more than just powerful tools for improving overall system accuracy, performance, robustness, and/or cost; they can also be used to influence how data is collected. In this section, the advantages of redesigning how ground truth data is collected are shown in the context of providing a more accurate text summarization system.

In bringing together a set of two or more summarization engines (with no upper limit on the number chosen), we wish to find the means of ranking the individual engines. One means of achieving this, having each summarization engine provide a summary and then having humans evaluate each summary and ranking them relatively, is both time-consuming and provides only a binary datum. This “binary” approach is unsatisfying, as we cannot act on the decision other than to select one summarizer over (an)other summarizer(s). We therefore wish instead to use a meta-algorithmic-enabling approach, wherein the summarizers provide the same type of output (in this case the same number of sentences, N = 10). Summarization can be extractive or abstractive (see Section 3.4.5); we are using the more common extractive technique—which simply replicates the original text that is determined to be the most salient for the summary. Thus, the extracted sentences, in order, are the summarization. Table 10.1 illustrates the ranked order of sentences for three summarizers for a sample document comprised 35 sentences. Summarizer 1 selected sentence 4 as its most salient sentence, followed by sentence 7, and so on.

The original text (an article) contains 35 sentences, and the three individual summarizers evaluated each selected the 10 most salient sentences and they are assigned weights in inverse order to the ranking (the highest ranked sentence receives weight = 10.0, the second highest ranked sentence receives weight = 9.0, and so forth). Next, human volunteer evaluators are presented with the original text (all 35 sentences) along with the complete set (union) of all sentences ranked by all summarizers. The volunteers then select what they think are the most relevant 10 sentences and order them from 1 to 10. A score of 1 indicates that to them are the most important sentence in the article.

In the example, this set of all significant sentences includes only the 15 sentences {1, 3, 4, 5, 6, 7, 9, 14, 19, 24, 25, 29, 30, 33, 35}. We can see from this that there is a tendency to select

| Rank | Summarizer 1 | Summarizer 2 | Summarizer 3 | Weighting |
|---|---|---|---|---|
| 1 | 4 | 7 | 1 | 10.0 |
| 2 | 7 | 1 | 14 | 9.0 |
| 3 | 3 | 6 | 4 | 8.0 |
| 4 | 14 | 29 | 3 | 7.0 |
| 5 | 25 | 19 | 7 | 6.0 |
| 6 | 9 | 4 | 19 | 5.0 |
| 7 | 1 | 5 | 25 | 4.0 |
| 8 | 33 | 3 | 30 | 3.0 |
| 9 | 19 | 33 | 9 | 2.0 |
| 10 | 35 | 14 | 24 | 1.0 |