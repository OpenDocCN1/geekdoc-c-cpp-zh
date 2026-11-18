
ism function. However, our system has all three characteristics: detecting cross language plagiarism, parallelizing by MapReduce model, and exploiting Cloud technology.

## 3 System Design

In this system, the process is divided into phases connected together by Hadoop pipeline. Output of one phase will be input of the following phase. All these phases are implemented using Hadoop MapReduce [11], each one is one Map-Reduce cycle.

In Translation phase, suspicious documents are translated into English by Google Translate API. The next step is Candidate retrieval step divided into 3 phases:

![](img/207b1156b3e1975e9436d1783250becc_2126_0.png)

- 1. Splitting phase: Each translated suspicious document is split into chunks of one sentence.
- 2. Searching phase: Each chunk will be sent to Google Web Search as search query to get list of web pages that are most related to that chunk.
- 3. Crawling phase: All web pages are downloaded. Then the system extracts their text contents using Boilerpipe library.

The next step is Detail comparison, which has only one phase – Comparison. In this phase, extracted text contents are compared with translated suspicious document. The output will be input of Summarization phase which decides whether the suspicious document is plagiarized or not.

To measure semantic similarity of two words, we use algorithm proposed by Zhibiao Wu and Martha Palmer[7] with some modification.

```
similarity(S_1, S_2) = \frac{\sum_{w_i \in S_1, w_j \in S_2} max(similarity(w_i, w_j))}{len(S_1) + len(S_2)}
```

Where:

- W_i is a word in the sentence S_1, W_j is a word in the sentence S_2.
- similarity(W_i, W_j) is semantic similarity score between W_i, W_j computed by using the algorithm of Zhibiao Wu and Martha Palmer[7]
- len(S_i) is number of words in the sentence S_i, len(S_j) is number of words in the sentence S_j.

To decide whether a suspicious sentence is plagiarized or not, we use the following steps. Firstly, for each sentence in the suspicious document we calculate similarity score between it and source sentences (sentences extracted from web pages, they may be used as the source for plagiarism). Then, choose the highest score as similarity score of that sentence. If sentence gets higher score its higher chance the sentence is plagiarized. We will identify the threshold later in the experiment part.

For deciding whether the document D is plagiarized, we calculate its similarity score based on similarity score of sentences in D, called it score(D). If D gets higher score its higher chance D is plagiarized. We discuss about the threshold later in the experiment part. We proposed two methods for computing score(D): simple average in which we consider all sentences in the suspicious document D have the same role which means no sentence is more important than the others, weighted average in which we consider the length of sentences which means a long sentence is more important than a short sentence.

## 4 Experiment and Discussion

### 4.1 Development Environment

For developing the system, we used the following software, libraries, web services and hardware:

- 1. Software:
  - Apache Hadoop 1.2.1 [11]
  - Ubuntu Server 12.04 server edition [12]
  - Sun JDK 1.7 [13]
  - Library: WS4J 1.0.1 (WordNet Similarity for Java) [14] and Porter Stemmer in Java (from author of algorithm) [15]
  - Web service: Google Web Search API [16]
- 2. Hardware:
  - 4 virtual machines: 1 namenode, 3 datanodes.
  - Each node has VM: 1 processor, 1GB RAM, 10GB hard disk.

For testing, we collected 300 documents as the following method:

- 1. 100 Plagiarized documents translated by human (dataset DS_DH)
  - 50 news articles translated by human into Vietnamese from English were downloaded from website Cô Việt - Tra tir [9]. These articles can be treated as kind of plagiarism in our testing.
  - 50 short stories translated by human into Vietnamese from English, were downloaded from Internet randomly.
- 2. 100 Plagiarized documents translated by Google Translate (dataset DS_DG)
  - We translated English version of 100 documents above into Vietnamese by Google Translate.
- 3. 100 Not plagiarized documents (dataset DS_DN)
  - 100 news articles in Vietnamese only, got from website Tin nhanh VnExpress [10]. This is a local online newspaper (doesn't have English version).

Each document above has 5 sentences. So, we have a dataset of 500 Plagiarized sentences which is translated by human (dataset DS_SH), 500 Plagiarized sentences translated by Google Translate (dataset DS_SG), and 500 Not plagiarized sentences (dataset DS_SN)

![](img/207b1156b3e1975e9436d1783250becc_2128_0.png)

Fig. 4. Comparison between execution time and number of map tasks

### 4.2 Performance Testing

In testing, we run 2 test cases: 1 document and 3 documents. For each case, we run 6 times in which we change the value of sentence_per_chunk. Our purpose is to determine which value of sentence_per_chunk is the best. The result from figure 4 shows that most of execution time is in Comparison phase. If we want to improve the speed of overall system, we should focus on this phase. The best value of sentence_per_chunk is 50. At this configuration, comparison time of a pair of sentences is about 0.55 second.

### 4.3 Accuracy Test

In Accuracy test, we did 3 tests with all datasets in which we used two datasets DS_SH and DS_SN for human translation and DS_SG and DS_SN for Google translation. First, we did accuracy test at sentence level by human translation and Google translation with 1000 sentences in total. Then, we did accuracy test at document level by human translation and Google translation using the simple average and weighted average method with 200 documents in total.

| Detect result | True (DS SH) | False (DS SN) |
|---|---|---|
| True | 264 (26.4%) | 204 (20.4%) |
| False | 236 (23.6%) | 296 (29.6%) |
| Accuracy | 56% | |

| Detect result | True (DS SG) | False (DS SN) |
|---|---|---|
| True | 305 (30.5%) | 204 (20.4%) |
| False | 195 (19.5%) | 296 (29.6%) |
| Accuracy | 60.1% | |

| Detect result | True (DS DH) | False (DS DN) |
|---|---|---|
| True | 27 (13.5%) | 39 (19.5%) |
| False | 73 (36.5%) | 61 (30.5%) |
| Accuracy | 44% | |

| Detect result | True (DS DG) | False (DS DN) |
|---|---|---|
| True | 41 (20.5%) | 39 (19.5%) |
| False | 59 (29.5%) | 61 (30.5%) |
| Accuracy | 51% | |

| Detect result | True (DS DH) | False (DS DN) |
|---|---|---|
| True | 37 (18.5%) | 42 (21%) |
| False | 63 (31.5%) | 58 (29%) |
| Accuracy | 47.5% | |

Table 6. Accuracy at document level, Google translation using weighted average method

| Detect result | True (DS DG) | False (DS DN) |
|---|---|---|
| True | 53 (26.5%) | 42 (21%) |
| False | 47 (23.5%) | 58 (29%) |
| Accuracy | 55.5% | |

### 4.4 Discussion

The architecture is flexible. Its parts (phases) are independent. We can change any part without affecting the others. For example: If we want to use Microsoft Bing instead of Google Web Search, just change the Searching part. If we want to use other similarity computation algorithm, just change the Comparison part. Scale up and scale out are easy. It is the benefit of using Hadoop MapReduce framework. Comparison time of one pair of sentences is about 0.55 second. It is slow and need to be improved in the future works. Our system does parallel tasks very well.

The accuracy of Google translation cases is better than the accuracy of human translation cases. It is because human translation is more flexible than machine translation. The accuracy of sentence level is better than the accuracy of document level. It means our methods of scoring document are not good enough.

We consider two methods of scoring document: simple average and weighted average. In theory, the accuracy of weighted average should be better than the accuracy of simple average. It is because the longer sentence is often more specific than the shorter sentence, so that its search results is likely better than the shorter sentence’s results. But the experiment result shows that it is not much better. It may be because each testing document has only 5 sentences, the length of them are not so different.

## 5 Conclusions and Future Works

### 5.1 Conclusions

In this paper, we implemented a cross-language plagiarism detection system by using semantic similarity algorithm to compare sentences, using MapReduce framework to speed up detection speed, using cloud based language translator to translate the suspicious document, and exploiting search engine to search all possible documents. The testing result shows that the architecture is flexible and the system performance is good enough.

### 5.2 Future Works

The architecture and performance of our system are good enough, but the detection accuracy still needs to be improved. In future works, we consider to optimize the measuring sentences semantic similarity algorithm for getting better comparison time, find out a better method of scoring document, use whole sentence as keyword for
