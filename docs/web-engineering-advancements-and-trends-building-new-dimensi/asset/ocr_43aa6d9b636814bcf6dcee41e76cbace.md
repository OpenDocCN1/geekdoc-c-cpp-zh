matching of the terms in the documents and query is calculated based on finding the matching terms and the frequency analysis of the importance of the terms in discriminating the documents (tf*idf weighting). It can be perceived that the semantics of the terms is given mainly by its frequency analysis rather than linguistic analysis. There are a number of semantic distance measurements that have been developed in the natural language researches (Budanitsky, 1999). It is possible that adopting the semantic distance that is based on linguistic instead of frequency analysis may lead to a better search because it may partially solve the two more serious drawbacks.

Most information retrieval systems base there operation on word-or-term-level matching. There are attempts in using phrases with aim to improve precision. Similar to word matching, phrases matching can be improved by query expansion and sense disambiguation.

Having presented the problem inherent in the information retrieval systems, the next sections present the discussion on the ontological approaches that have been investigated in order to eliminate the problems.

# Query Expansion

Voorhees (1994) suggests that WordNet can be used in information retrieval for query expansion. Query expansion is considered to be one of the techniques that can be used to improve the retrieval performance of short queries. Most of the indexing and retrieval methods are based on statistical methods; short queries posed challenges to this model due to the limited amount of information that can be gathered during its processing.

In expanding the query, Voorhees suggests the used of synonyms, hypernyms, hyponyms, and their combinations. The results showed that the use of synonyms, hypernyms, and hyponyms are significant in the retrieval performance for short queries, but little improvement when they are applied to the long query.

A more comprehensive study was conducted by Smeaton and Berrut (1995). They incorporated both the word sense disambiguation and query expansion into the information retrieval. However, they reported a decrease of performance instead of improvement.

The shortcoming of WordNet in supporting query expansion is also reported by Mandala, Tokunaga, and Tanaka (1999, 1998). To overcome the limitation, additional thesauri are added to complement WordNet. The results showed that the combined thesauri produced much higher recall and precision in comparison to using WordNet alone. This observation is supported by Hsu, Tsai, and Chen (2006). Their findings suggest that WordNet can improve the performance of the retrieval if the specific terms that represent the topic are found in WordNet. They called these terms as kernel words.

The impact of WordNet in query expansion shows more prominent results in the phrase-based retrieval as reported by Liu, Liu, Yu, and Meng (2004). The works previously discussed in this section base their retrieval on term or word-level. In the word-level retrieval, the query expansion based solely on WordNet does not give substantial improvement in the precision and recall.

# Word Senses Disambiguation

A word may have a number of different meanings depending on its context. For example the word arms could mean limbs or weaponry. In WordNet, the word context is called sense. In most information retrieval systems, the sense of the words or terms is ignored during the retrieval. Researchers adopted this approach with the premise that ignoring the senses may broaden the search results which in turn will improve the recall. The increase of the recall in some cases may lead to the decrease in precision. In view to disambiguate senses for information retrieval, Voorhees (1993) proposed the use of WordNet. The proposed model used the hyponomic relations to determine the sense of