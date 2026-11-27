

```
Algorithm 2 Extract triplets
INPUT: Raw Text T
OUTPUT: Subject-Action-Object triplets
1: S <- tokenize(T) - extract sentences
2: result <- {}
3: for EACH Sentence S do
4:   W <- words(S)
5:   for EACH word w in W do
6:     Extract part of speech P(w)
7:     Extract root word L(w)
8:     Extract word dependency D(w, w1)
9:     Extract dependency type DT(w, w1)
10:    Extract type for each verb t(w) is verb
11:    for EACH Subject-action-object triplet (s, a, o) do
12:      result <- result U (L(s), T(a), L(o))
13:    end for
14:    for EACH noun-adjective pair (s,j) do
15:      result <- result U (L(s), state, L(j))
16:    end for
17:    for EACH noun-noun pair (n1, n2 | n2 = obj(n1)) do
18:      result <- result U (L(n1), state, L(n2))
19:    end for
20:  end for
21: end for
22: return result
```

![](img/c6b1bfa9df48bd78e0ae00d345623c12_297_0.png)

表 III
| 主语 | 动作类型 | 宾语 |
| :--- | :--- | :--- |
| architecture | refers to | structure |
| software | has | architecture |
| structure | has | level |
| level | is | high |
| system | has | structure |
| software | has | system |
| architecture | is | discipline |
| discipline | creates | structure |
| discipline | has | documentation |
| documentation | has | structure |

between two words. The word “software architecture” is a subject in relation to the verb “refers to”。

This figure shows the lemma for each word in the sentence, the part-of-speech using standard natural language notation and the relation type among words in the sentence. An example of a noun-verb-object triplet is “software architecture”, “refer to”, and “structure”。The first noun is the subject with a term frequency of 0.75 in our dictionary and it has a 60% probability it refers to an artifact, 20% probability it refers to a cognitive process, and 20% probability that it refers to a
![](img/c6b1bfa9df48bd78e0ae00d345623c12_297_1.png)
human activity. Similarly, the noun “structure” is the object in the sentence and it refers to artifact, attribute, and cognition with probabilities 50%, 27% and 14.8% respectively. The verb “refer to” can be categorized as communication, stative, and cognition with probabilities 46.2%, 26.7% and 17.9% respectively. The Table III shows all the triplets extracted from this sentence.

### C. Determining Contextual Entailments

One characteristic of text communication is the variability of semantic expression, where people express the same meaning can using different words [20]。To better generalize our models we need to evaluate words for which the meaning can be inferred from used in our text. For example, when analyzing the text provided above, one may imply that the use of the word “software system” may entail with some degree of relevance the word “application”。That means that two different people may use the two words to convey the same meaning. In general, contextual entailments generation requires both understanding of language as well as common background knowledge and can be acquired by analyzing a large corpus of data. For the purpose of this article we will use the TextRazor [21] to generate contextual entailments.

| Word | Entailed Word | Contextual probability P | Term Frequency f | Choquet C | Relevant? |
| :--- | :--- | :--- | :--- | :--- | :--- |
| architecture | architecture | 1.000 | 0.7540 | 0.3084 | Yes |
| architecture | system | 0.697 | 0.9691 | 0.2776 | Yes |
| architecture | structure | 0.561 | 0.7488 | 0.1726 | Yes |
| architecture | design | 0.439 | 0.8725 | 0.1574 | Yes |
| architecture | layout | 0.399 | 0.5118 | 0.0530 | No |
| refer | refer | 1.000 | 0.6431 | 0.6152 | Yes |
| refer | utilize | 0.270 | 0.7600 | 0.0517 | No |
| refer | capability | 0.241 | 0.3342 | 0.0642 | No |
| refer | use | 0.171 | 0.8563 | 0.1368 | Yes |
| structure | form | 0.167 | 0.7291 | 0.1164 | Yes |
| structure | structure | 1.000 | 0.7488 | 0.2021 | Yes |
| structure | system | 0.605 | 0.9691 | 0.2519 | Yes |
| structure | architecture | 0.941 | 0.7540 | 0.1906 | Yes |
| structure | framework | 0.843 | 0.7646 | 0.1740 | No |
| structure | design | 0.769 | 0.8725 | 0.1811 | No |

TextRazor provides for each word or phrase a list of possible entailments, by taking into account meaning of the initial word in its context and provides a confidence score for each conceptual entailment. TextRazor uses DBpedia and FreeBase as knowledgebases for their text processing.

Table IV shows the top five entailments for each word in the triplet “architecture -refer_to -structure” in the columns “Entailed word” and the probability of entailment in the column “ Contextual probability”。According to this data, there is a probability of 27% that the meaning of the word “refer” can be converted by using the word “utilize”。Note that TextRazor returned a large set of entailed words. 12 entailments for “architecture”, 127 entailments for “refer”, and 43 entailments for “structure”。Also, due to different context the two usages of the word “structure” will return different probabilities for entailment variations.

### D. Model reduction using Choquet integral

There are two main issues with using the TextRazor service to generate the list of entailed words. First, TextRazor uses general knowledge bases to generate the list of entailed words. This means that this list may not be directly applicable to the software development domain which is specialized and idiosyncratic. Secondly, the number of entailed words is very large. This results in increased complexity in generating the models. To address these two issues we use the Choquet integral to aggregate and retain only the most relevant knowledge in our models [22]。

The discrete Choquet integral can be used as a generalized method of knowledge aggregation[22]。Consider that we have a set of entailments E(w) = {w1, w2,...wn} with contextual probabilities Pe(E(w)) = {Pe(w1), Pe(w2),...Pe(wn)}。The set of entailed words has the term frequency f(E(w)) = {f(w1), f(w2),...f(wn)}。These formulas represent a non-decreasing permutation of the input entailed words on f(w)。The Choquet integral of each entailed word Cc(w) is given in the equation below.

$C_c(w(i)) = f(w) * (P_c(x(i)) - P_c(x(i-1))$ (2)

In this formula, $x_i$ refers to the Choquet capacity contained in the set $\{w_1, ..., w_i\}$。As seen in this formula, this methods assigns a higher relevance to the words relevant to the community, that have higher term frequency, as well as words that have higher entailment probability. For example, in Table IV the use of word “structure” entails the word “system” with a probability of 76.9%。However, the word system has a higher relevance in the context of software development and consequently it will have a higher Choquet relevance. After we compute the Choquet integral of each entailed word, we reduce the set of entailed using $\chi^2$ methods on the Choquet relevance value[23]。The final decision to keep the entailed word in the result is shown in the last column of the Table IV.

### E. Model construction

To construct the model, we cross-product all the entailed words in each triplet. In the example shown in Table IV will result in 36 triplets with different degrees of relevance determined by the Choquet relevance. An example of such transformation is shown in Table V for triplet “architecture - refer - structure”。In total, there are 36 category triplets of which we show, due space constraints, only the ten most relevant ones. All the word in each triplet are then assigned to WordNet categories. In this example the relevance of each category triplet is computed as the average of the Choquet

| Cnt | Subject category | Verb category | Object category | Relevance |
| :--- | :--- | :--- | :--- | :--- |
| 1 | artifact | communication | artifact | 0.5160 |
| 2 | artifact | stative | artifact | 0.4639 |
| 3 | artifact | communication | attribute | 0.4380 |
| 4 | artifact | cognition | artifact | 0.4114 |
| 5 | artifact | communication | artifact | 0.3954 |
| 6 | artifact | communication | cognition | 0.3859 |
| 7 | artifact | stative | attribute | 0.3827 |
| 8 | action | communication | artifact | 0.3546 |
| 9 | cognition | communication | artifact | 0.3434 |
| 10 | artifact | cognition | attribute | 0.3306 |

