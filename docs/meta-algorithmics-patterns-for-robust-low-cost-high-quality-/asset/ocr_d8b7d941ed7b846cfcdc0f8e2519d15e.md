Table 10.3 Weight (weighting of rank multiplied by the relative human ranking) of each individual sentence selected by each summarizer, and total weight of the summarizer (sum of all weights). The overall weight of Summarizer 3, at 600.0, is slightly higher than that of Summarizer 1, at 596.0. The lowest weight is for Summarizer 2, at 564.0.

| Rank of the Sentence | Summarizer 1 | Summarizer 2 | Summarizer 3 |
|---|---|---|---|
| 1 | 110.0 | 140.0 | 150.0 |
| 2 | 126.0 | 135.0 | 108.0 |
| 3 | 104.0 | 80.0 | 88.0 |
| 4 | 84.0 | 21.0 | 91.0 |
| 5 | 24.0 | 48.0 | 84.0 |
| 6 | 45.0 | 55.0 | 40.0 |
| 7 | 60.0 | 20.0 | 16.0 |
| 8 | 21.0 | 39.0 | 3.0 |
| 9 | 16.0 | 14.0 | 18.0 |
| 10 | 6.0 | 12.0 | 2.0 |
| Total weight | 596.0 | 564.0 | 600.0 |

not much different. If the use of one of these summarizers is much less expensive than the use of the other (e.g., it is open source software as opposed to commercial off-the-shelf software), then, the one would be selected.

Clearly, the RHW approach outlined here offers a second level of comparison among summarization engines. It also ensures a blind evaluation, since the person providing the sentence order does not know which sentences have been selected by the summarizers. Importantly, the approach gives relative, quantitative comparative data. In the simple example shown above, Summarizers 1 and 3 are shown to be very similar in overall weighting, and relative speaking more highly weighted than Summarizer 2. For a much larger sample set, such relative differences would be very important—they would indicate that Summarizers 1 and 3 are more or less interchangeable in quality and value. These differences would also indicate that Summarizer 2 should not be used in place of Summarizers 1 and 3.

The third level of value provided by this approach is more subtle. In providing a full ranking to all of the sentences in all of the combined set of summarizations, this method allows us to explore many different combinations of two or more summarizers (i.e., meta-algorithmic patterns). One of the simplest meta-algorithmic patterns is the Voting pattern, which is made possible by the RHW approach. This pattern, when applied to summarization, consists of adding the relative weighting for the ranking of each individual summarizer for each sentence. These values are tabulated in the second column of Table 10.4. To illustrate how this proceeds, consider sentence 7 in the original article. For Summarizer 1, sentence 7 is ranked second (9.0 weighting); for Summarizer 2, it is ranked first (10.0 weighting); and for Summarizer 3, it is ranked fifth (6.0 weighting). The combined weighting, 9.0 + 10.0 + 6.0, is 25.0, and is the highest of any sentence. Similarly, sentence 1 (23.0) and sentence 4 (23.0), with the tie-breaker being the second ranking value, are the next two highest weighted sentences by the combination of summarizers. This {7, 1, 4} is different from the ranking provided by the human evaluators; namely, {1, 7, 3} (Table 10.2). If the ranked order of a given summarizer