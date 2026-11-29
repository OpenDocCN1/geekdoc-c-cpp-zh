Moreover, we also expected that the LCH would outperform the edge counting technique due to its normalization on the tree depth. The results depicted in both Figure 3 and 4 place the tf*idf approach to be the best.

We investigated further the results to find the explanation on the poor performance of the semantic weightings. The first thought suggested that the semantic weighting may not be a good technique to improve precision because it causes the relevant documents to be closely clustered in the ranking. To observe this possibility, we calculate the distance between the position of the first relevant document and the last relevant document in the ranking. This data can show the spread of relevant documents in the ranked output. Figure 5 shows the distance of the relevant documents for a sample of 12 queries in the ADI collection.

The graph shows that the Wang and the edge models have the value of the distance closer to the central point of the graph. It shows that for all the 12 queries, the number of documents in between the first found relevant document and the last found relevant document for the tf*idf approach is greater than other weighting techniques. This

observation shows that the semantic weighting creates a closer cluster of relevant documents compared to the output of the tf*idf. The cluster is created around the middle of the ranking. From this observation, it is possible that the semantic weights may actually pull the relevant documents from the top ranked into a lower rank around the middle of the ranking and pull out the lower ranked relevant documents towards the middle ranks. From the point of view of retrieval, this behaviour is not ideal.

# CONCLUSION

The impact of ontologies, such as WordNet, on the performance of information retrieval has been investigated and possible improvement to the semantic indexing model has been proposed. The investigation suggests that the use of WordNet alone as an ontology to improve information retrieval performance is not appropriate. WordNet as an ontology for information retrieval has the following characteristics that may not be ideal for supporting information retrieval tasks:

Figure 5. Distance between the highest ranking and the lowest ranking of relevant documents

![](bbox=[0.22, 0.62, 0.75, 0.91])