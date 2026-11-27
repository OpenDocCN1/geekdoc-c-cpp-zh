```
Algorithm 2 Extract triplets
INPUT: Raw Text T
OUTPUT: Subject-Action-Object triplets
1: S <- tokenize(I) - extract sentences
2: result <- {}
3: for EACH Sentence S do
4:   W <- words(S)
5:   for EACH word w in W do
6:     Extract part of speech P(w)
7:     Extract root word L(w)
8:     Extract word dependency D(w, w1)
9:     Extract dependency type DT(w, w1)
10:    Extract type for each verb t(w) is verb
11:    for EACH Subject-action-object triplet (s, a, t) do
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

![](bbox=[0.5, 0.06, 0.92, 0.35])

# TABLE III
TRIPLETS EXTRACTED FROM THE PARSED DEPENDENCY TREE

| Subject | Action Type | Object |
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

between two words. The word “software architecture” is a subject in relation to the verb “refers to”.

This figure shows the lemma for each word in the sentence, the part-of-speech using standard natural language notation and the relation type among words in the sentence. An example of a noun-verb-object triplet is “software architecture”, “refer to”, and “structure”. The first noun is the subject with a term frequency of 0.75 in our dictionary and it has a 60% probability it refers to an artifact, 20% probability it refers to a cognitive process, and 20% probability that it refers to a

![](bbox=[0.08, 0.65, 0.48, 0.89])

human activity. Similarly, the noun “structure” is the object in the sentence and it refers to artifact, attribute, and cognition with probabilities 50%, 27% and 14.8% respectively. The verb “refer to” can be categorized as communication, stative, and cognition with probabilities 46.2%, 26.7% and 17.9% respectively. The Table III shows all the triplets extracted from this sentence.

# C. Determining Contextual Entailments

One characteristic of text communication is the variability of semantic expression, where people express the same meaning can using different words [20]. To better generalize our models we need to evaluate words for which the meaning can be inferred from used in our text. For example, when analyzing the text provided above, one may imply that the use of the word “software system” may entail with some degree of relevance the word “application”. That means that two different people may use the two words to convey the same meaning. In general, contextual entailments generation requires both understanding of language as well as common background knowledge and can be acquired by analyzing a large corpus of data. For the purpose of this article we will use the TextRazor [21] to generate contextual entailments.