
Figure 3. Exact term matching results

![](img/cb34da926220bc9a2225f5ac7bf373c8_69_0.png)

Figure 4. Substring term matching results

![](img/cb34da926220bc9a2225f5ac7bf373c8_69_1.png)

word may actually exist in the taxonomy. We try to reduce the impact of the stemming by using the substring matching instead of the full-word matching in the WordNet. Using this approach we managed to reduce the number of false non-matching cases. Figure 3 and Figure 4 show the results of the experiments.

It is interesting to observe that the nonsemantic weight, tf*idf weighting, outperforms all the semantic indexing techniques, including the Wang and Brookes' technique. To the best of our knowledge we have followed exactly the model described in their work (Wang & Brookes, 2004); however, we never managed to get the same results during the experiments. In order to make the comparison objective, we use our implementation of the Wang and Brookes' results in our discussion. We made sure that all the parameters such as stemming algorithm, stop list, and tf*idf weights for the document-term matrix were kept the same.

The results were not as anticipated. We expected that the semantic weightings would perform better than the traditional tf*idf weighting.

Moreover, we also expected that the LCH would outperform the edge counting technique due to its normalization on the tree depth. The results depicted in both Figure 3 and 4 place the tf*idf approach to be the best.

We investigated further the results to find the explanation on the poor performance of the semantic weightings. The first thought suggested that the semantic weighting may not be a good technique to improve precision because it causes the relevant documents to be closely clustered in the ranking. To observe this possibility, we calculate the distance between the position of the first relevant document and the last relevant document in the ranking. This data can show the spread of relevant documents in the ranked output. Figure 5 shows the distance of the relevant documents for a sample of 12 queries in the ADI collection.

The graph shows that the Wang and the edge models have the value of the distance closer to the central point of the graph. It shows that for all the 12 queries, the number of documents in between the first found relevant document and the last found relevant document for the tf*idf approach is greater than other weighting techniques. This observation shows that the semantic weighting creates a closer cluster of relevant documents compared to the output of the tf*idf. The cluster is created around the middle of the ranking. From this observation, it is possible that the semantic weights may actually pull the relevant documents from the top ranked into a lower rank around the middle of the ranking and pull out the lower ranked relevant documents towards the middle ranks. From the point of view of retrieval, this behaviour is not ideal.

## CONCLUSION

The impact of ontologies, such as WordNet, on the performance of information retrieval has been investigated and possible improvement to the semantic indexing model has been proposed. The investigation suggests that the use of WordNet alone as an ontology to improve information retrieval performance is not appropriate. WordNet as an ontology for information retrieval has the following characteristics that may not be ideal for supporting information retrieval tasks:

Figure 5. Distance between the highest ranking and the lowest ranking of relevant documents

![](img/cb34da926220bc9a2225f5ac7bf373c8_70_0.png)

- WordNet contains mainly general English terms. Domain-specific terms or proper names are not represented. Hence many of the retrievals that contain domain-specific terms or proper names will not improve.

- Relations between terms are limited to a single speech. It is not possible to find relation of an adjective and a noun in WordNet. Hence, in the semantic indexing, it is not possible to derive the relation between the color “green” with the concept of “forest” for example.

The first problem stated above is exacerbated by the fact that ADI collection is a small and confined collection. There are many specific computing terms that cannot be found in WordNet. In a small collection such as ADI, improving recall has less negative impact to the level of precision. Hence, a traditional retrieval model based on Porter's stemming algorithm and vector space model produces good results without additional semantic processing using WordNet. This observation has been reported by all related work reviewed in this article. The use of WordNet to improve precision does not provide significant improvement, if not any.

Does this mean that an ontology does not have any role in information retrieval? The answer is no. Ontologies can still play a role in improving the performance of information retrieval, provided the following considerations are observed:

- The ontology used in the retrieval has to be domain or collection specific. WordNet can be used as a starting point and needs to be either combined with other ontologies or be expanded with domain-specific entries.

- Traditional test collections such as ADI, CACM, and MEDLINE tend to favor a model that has a very high recall due to its small size and narrow topic scope. The nature of information retrieval has slightly changed with the introduction of the Internet. The number of possible matching documents is very large, and hence, having a very high recall may not be necessary. It is possible that the user will be satisfied with looking at only 2% of the total matching documents. However, the user will expect that this 2% be highly relevant. Hence, we may need to investigate further in the future a way to report the results of experiments in information retrieval. Recall may not be an important factor in searching information on the World Wide Web.

The debate on the impact of ontology in information retrieval will continue; however, without finding an appropriate test bed and a way of reporting the results, the true potential of ontology in improving the performance of information retrieval may not be ever realized. It is a challenge for the information retrieval community to find a new way of reporting the results according to the evolution in the nature of the way users use the World Wide Web to find information.

## REFERENCES

Benitez, A. B., Chang, S. F., & Smith, J. R. (2001, October). IMKA: A multimedia organization system combining perceptual and semantic knowledge. Paper presented at the ACM Multimedia, Ottawa, Canada.

Brampton, A., Krishnaswamy, S., & Indrawan, M. (2005). A semantic distance measure for matching Web services. Paper presented at the Web Information Systems Engineering – WISE 2005 Workshops (pp. 217-226).

Budanitsky, A. (1999). Lexical semantic relatedness and its application in natural language processing (Tech. Rep. CSRG-390). University of Toronto, Computer Systems Research Group.

Calusco, M. L., Galli, M. R., & Chiotto, O. (2005, October 31-November 2). Contextual ontologies for the Semantic Web: An enabling technology. In Proceedings of the Third Latin American Web Congress (LA-WEB) (p. 98). Washington, D.C.: IEEE Computer Society.

Chen, S., Alahakoon, D., & Indrawan, M. (2005). Background knowledge driven ontology discovery: Paper presented at the 2005 IEEE International Conference on e-Technology, e-Commerce and e-Service (EEE '05) (pp. 202-207).

Liu, S., Liu, F., Yu, C., & Meng, W. (2004, July). An effective approach to document retrieval via utilizing wordNet and recognizing phrases. In Proceedings of the 27th Annual International ACM SIGIR Conference, Sheffield, UK, (pp. 266-272).

Deerwester, S., Dumais, S. T., Furnas, G. W., Landauer, T. K., & Harshman, R. (1990). Indexing by latent semantic analysis. Journal of the American Society for Information Science, 41(6), 391-407.

Mandala, R., Tokunaga, T., & Tanaka, H. (1998). The use of WordNet in information retrieval. In S. Harabagiu (Ed.), Use of WordNet in Natural Language Processing Systems: Proceedings of the Association for Computational Linguistics Conference, Somerset, NJ, (pp. 31-37).

Dou, D., LePendu, P., Kim, S., & Qi, P. (2006, April 3-7). Integrating databases into the semantic Web through an ontology-based framework. In Proceedings of the 22nd International Conference on Data Engineering Workshops (ICDEW '06) (Vol. 00, p. 54). Washington, D.C.: IEEE Computer Society.

Mandala, R., Tokunaga, T., & Tanaka, H. (1999). Complementing WordNet with Roget and corpus-based automatically constructed thesauri for information retrieval. In Proceedings of the Ninth Conference of the European Chapter of the Association for Computational Linguistics, Bergen.

Hachey, B., & Grover, C. (2005, June 6-11). Automatic legal text summarization: Experiments with summary structuring. In Proceedings of the 10th International Conference on Artificial intelligence and Law (ICAIL '05), Bologna, Italy, (pp. 75-84). New York: ACM Press.

Moldovan, D. I., & Mihalcea, R. (2000). Using WordNet and lexical operators to improve Internet searches. IEEE Internet Computing, 4(1), 34-43.

Hsu, M. H., Tsai, M. F., & Chen, H. H. (2006, October 16-18). Query expansion with ConceptNet and WordNet: An intrinsic comparison. In Proceedings of the Third Asia Information Retrieval Symposium, Singapore, (LNCS 4182, pp. 1-13).

Rack, C., Aranbowski, S., & Steglich, S. (2006, July 23-27). Context-aware, ontology-based recommendations. Paper presented at the International Symposium on Applications and the Internet Workshops.

Huang, J., Dang, J., & Huhns, M. N. (2006, September 18-22). Ontology reconciliation for service-oriented computing. In Proceedings of the IEEE International Conference on Services Computing (pp. 3-10). Washington, D.C.: IEEE Computer Society.

Richardson, R., & Smeaton, A. F. (1995). Using WordNet in a knowledge-based approach to information retrieval (Tech. Rep. CS-0395). Dublin City University, School of Computer Applications.

Khan, L., & Luo, F. (2002). Ontology construction for information selection. In Proceedings 14th IEEE International Conference on Tools with Artificial Intelligence (pp. 122-127).

Smeaton, A. F., & Berru, C. (1995). Running TREC-4 experiments: A chronological report of query expansion experiments carried out as part of TREC-4. In Proceedings of the Fourth Text Retrieval Conference (TREC-4). NIST Special Publication.
