+   4. How well did they use the system?
+   5. What factors were associated with successful or unsuccessful use of the system?
+   6. Did the system have an impact?

A simpler means of organizing the results of evaluation, however, groups approaches and studies into those which are system-oriented, i.e., the focus of the evaluation is on the IR system, and those which are user-oriented, i.e., the focus is on the user.

# 14.6.1 System-Oriented Evaluation

There are many ways to evaluate the performance of IR systems, the most widely used of which are the relevance-based measures of recall and precision. These measures quantify the number of relevant documents retrieved by the user from the database and in his or her search. Recall is the proportion of relevant documents retrieved from the database:

Recall = \frac{number of retrieved and relevant documents}{number of relevant documents in database} (14.12)

In other words, recall answers the question, for a given search, what fraction of all the relevant documents have been obtained from the database?

One problem with Equation (14.5) is that the denominator implies that the total number of relevant documents for a query is known. For all but the smallest databases, however, it is unlikely, perhaps even impossible, for one to succeed in identifying all relevant documents in a database. Thus, most studies use the measure of relative recall, where the denominator is redefined to represent the number of relevant documents identified by multiple searches on the query topic.

Precision is the proportion of relevant documents retrieved in the search:

Precision = \frac{number of retrieval and relevant documents}{number of documents retrieved} (14.13)

This measure answers the question, for a search, what fraction of the retrieved documents are relevant?

One problem that arises when one is comparing systems that use ranking versus those that do not is that nonranking systems, typically using Boolean searching, tend to retrieve a fixed set of documents and as a result have fixed points of recall and precision. Systems with relevance ranking, on the other hand, have different values of recall and precision depending on the size of the retrieval set the system (or the user) has chosen to show. Often we seek to create an aggregate statistic that combines recall and precision. Probably the most common approach in evaluative studies is the mean average precision (MAP), where precision is measured at every point at which a relevant document is obtained, and the MAP measure is found by averaging these points for the whole query.

A good deal of evaluation in IR is done via challenge evaluations, where a common IR task is defined and a test collection of documents, topics, and relevance judgments are developed. The relevance judgments define which documents are relevant for each topic in the task, allowing different researchers to compare their systems with others on the same task and improve them. The longest running and best-known challenge evaluation in IR is the Text Retrieval Conference (TREC, trec.nist.gov), which is organized by the U.S. National Institute for Standards and Technology (NIST, www.nist.gov). Started in 1992, TREC has provided a testbed for evaluation and a forum for presentation of results. TREC is organized as an annual event at which the tasks are specified and queries and documents are provided to participants. Participating groups submit “runs” of their systems to NIST, which calculates the appropriate performance measure(s). TREC is organized into tracks to geared for specific interests. A book summarizing the first decade of TREC grouped the tracks into general IR tasks [122]: