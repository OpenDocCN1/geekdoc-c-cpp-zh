| | Exact Term Run | Substring Term Run |
|---|---|---|
| Collection | ADI¹ | ADI ¹ |
| No of documents | 82 | 82 |
| No of queries | 35 | 35 |
| Stop List | SMART stop list | SMART stop list |
| Stemming | Porter's stemming in SMART. | No stemming |
| Ontology | WordNet 1.7 | WordNet 1.7 |
| Retrieval Model | Cosine similarity in SMART. | Cosine similarity in SMART |
| Weights | | |
| Traditional | Augmented $tf*idf$ in SMART | Augmented $tf*idf$ in SMART |
| Wang and Brookes | As the definition in this article. | As the definition in this article. |
| Edge counting | As the definition in this article. | As the definition in this article. |
| LCH | As the definition in this article. | As the definition in this article. |

# Term-Term Matrix with Semantic Distance

Based on Definition 3, Equation 1, and Equation 2, the new term-term matrix T for the edge counting and LCH methods can be represented as:

```
$T_{edge} = (r_{q_i,q_j})_{n \times n}$
```

where

```
$r_{v_y} = \begin{cases} 1 & if \ k = l \\ dist_{edge} & if \ \exists q_i, q_j \ in \ X \\ 0 & otherwise \end{cases}$ (3)
```

```
$T_{LCH} = (r_{q_i,q_j})_{n \times n}$
```

where

```
$r_{v_y} = \begin{cases} 1 & if \ k = l \\ dist_{LCH} & if \ \exists q_i, q_j \ in \ X \\ 0 & otherwise \end{cases}$ (4)
```

In this approach, instead of assigning value of 1 to two related terms, the exact distance measure between the two terms is calculated and is used to populate the term-term matrix.

# EXPERIMENTS AND RESULTS

We tested the performance of four different term weights: the traditional $tf*idf$, the Wang and Brookes', the edge counting, and the LCH. The SMART retrieval system was used to tokenize and identify the indexed words. The stop list and stemming were applied to all cases of term weights. In calculating the semantic distance, the WordNet 1.7 was used. We used the vector space retrieval model with cosine similarity for the retrieval. The WordNet is used to measure the semantic distances of the indexed terms in the corpus. We used the hyponymic relations of the noun speech in WordNet. The test is conducted in the ADI collection. Table 2 shows the setup of the two runs across 35 queries in ADI collection.

One issue that we encountered in using the WordNet to calculate the distance measure is the treatment of the stemmed word. We used SMART's stemming module which is based on Porter's stemming algorithm, hence the result of stemming is not necessarily a proper English word. In this case, it is possible that two words are not associated because the system could not find the matching string that represents the stemmed word in WordNet taxonomy, although the proper