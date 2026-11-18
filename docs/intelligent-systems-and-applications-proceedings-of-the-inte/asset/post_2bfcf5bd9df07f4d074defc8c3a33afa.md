
## Classify Blog Articles Using Queried Keywords

Yi-Hui Chen, Eric Jui-Lin Lu*, Tsai Ying Wu, Tsung Hau Lin

1 Department of Management Information Systems, National Chung Hsing University, Taichung 402, Taiwan
jllu@nchu.edu.tw; oldwu2011@gmail.com; mictsung@gmail.com
2 Department of Applied Informatics and Multimedia, Asia University, Taichung 413, Taiwan
chenyh@asia.edu.tw

### Abstract

According to a Technorati report, 40% of blog readers agree that blog content is better than content in mainstream media; 48% of bloggers believe network users will obtain knowledge through blogs within the next five years. However, blogs still exist like isolated islands. One approach to break this barrier is to use a clustering technique to link similar articles together. Traditionally, clustering methods utilize keywords extracted from whole articles. Because queried keywords represent user’s intentions, we believed they provide a better foundation for clustering methods. The experimental results show that the average precision and recall values of clustering methods based on queried keywords perform better than those of using social tagging and keywords extracted from whole articles. In addition, FCA+HAC using queried keywords outperforms other studied methods.

### Keywords

Formal concept analysis, blog clustering, queried keywords, social tagging

## 1 Introduction

It is reported that blogs are no longer just platforms for interaction with friends, but also channels for information sharing. Although users can find blog articles that they are interested in through search engines or links, it is not easy to obtain other related blog articles because blogs still exist like isolated islands; that is, there is no connection among them [1]. To overcome this limitation, clustering is a common technique to help build connections among blogs. The articles that have higher similarities will be grouped together. Common way to obtain the keyword set are (1) full-text keywords retrieval process [5] [6] [15], FKRP for short, (2) tagged/categorized process [7] [20] [23] (3) social tagging [13] [14] [16] [22], and (4) queried keywords [9] [11] [21].

1 Corresponding author: E. J. Lu is with the Department of Management Information Systems, National Chung Hsing University, Taichung, Taiwan R.O.C. (Phone: +886-4-22840864; fax: +886-4-22857173; e-mail: jllu@nchu.edu.tw). This paper is supported by Ministry of Science and Technology of Taiwan with the No. MOST103-2221-E-468-017.

Since queried keywords can represent users' intentions [9] [11] [21], collected by the Blog Connect can be used to represent the main concepts of a particular article [3] [4] and be used by clustering methods to obtain better accuracy.

In this paper, we redefine TF as TF' by using the frequency of queried keywords and TF' is used in designing clustering methods. As shown in the experimental results, the average precision value is increased by almost double. The FCA+HAC is the best clustering method when compares to the other methods and Lai et al.'s (2011) method. Moreover, the average recall value of FCA+HAC is 0.6482, while the recall value of Lai et al.'s method is only 0.0003.

## 2 Related works

Singh and Josh [18] calculated the TF-IDF value of each keyword ki for each article and then generated the document vector (DV) for each article. Different from traditional methods that use TF-IDF as vector weight, Shehata et al. [17] proposed both conceptual term frequency (CTF) and concept-based term frequency (TF) to calculate keyword weight. However, the method proposed by Shehata et al. cannot be applied to Chinese sentences since it is harder to distinguish the verbs in Chinese. Because FCA can illustrate the hierarchical relationships between articles and keywords, some research [5] [9] has used FCA to cluster articles. Gao and Lai [6] used FCA to generate formal concepts for all articles and then used the keyword weight (KW) to build a concept vector (CV) for each formal concept. Jehng [10] also used FCA to generate formal concepts for all articles and then created a document vector (DV) for each article. Finally, both K-means and HAC were used to cluster document vectors. The experimental result showed that HAC had better clustering results than K-means; however, the study did not further compare the authors' approach with traditional vectors built with TF or TF-IDF.

To help users effectively employ tags or their corresponding resources, past research has tried to use clustering techniques to discover the relationships among tags [22] and the relationships between tags and resources [13] [14] [16]. Lai et al. (2011) suggested that searching tags instead of tweets can save time and processing cost. In their experiments, TF-IDF values were used to build vectors and similarities were computed among vectors. The experiments showed that the average precision and average recall values based on tags are 0.51 and 0.0003, respectively, while the average precision and average recall values based on tweets are 0.45 and 0.0003, respectively.

## 3 Clustering methods

Generally speaking, users enter keywords in search engines such as Google or Yahoo to search information. The search engines show search results for users to link to the blog articles they desire. If the blog post users click has a Blog Connect (BC) widget embedded, the BC widget will collect keywords (called queried keywords) users entered and save them to the BC database.

First, the queried keywords of each blog post are retrieved from the BC database. Table 1 shows two example access records for the blog post d in the BC database. Using the queried keyword "ubuntu 10.4" from Table 1 as an example, "ubuntu10.4" is separated into "ubuntu10" and "4."

Table 1. Two example access records of the blog post d

| | Keyword | Time on page | Click_time |
|---|---|---|---|
| http://nondescript-hua.blogspot.com/2010/08/ubuntuubuntuserver-1.html | ubuntu10.4 | 30 | 2010-11-17 22:02:35 |
| hua.blogspot.com-2010/08/ubuntuubuntuserver-1.html | ubuntu10 | 18 | 2010-12-18 15:12:01 |

The most common way to calculate the weight of each keyword is to use TF-IDF. However, blog posts are written by bloggers with free will, and blog classification cannot in general be determined automatically; thus, IDF cannot be used in this study. In addition, since collected queried keywords do not contain all keywords of a post, this study redefines TF as TF'. TF' is defined as follows:

```
TF' = tf'_{k_i,d_a} = \frac{n_{k_i,d_a}}{\sum_{i=1}^m n_{k_i,d_a}} (1)
```

Table 2. Example of queried keywords before and after segmentation

| Before Segmentation | | After Segmentation | |
|---|---|---|---|
| Queried Keywords | Occurrences | Queried Keywords | Occurrences |
| ubuntu10.4 | 2 | ubuntu10 | 2+1=3 |
| ubuntu10 | 1 | 4 | 2 |
| Total | | Total | 5 |

Finally, the TF value for each queried keyword is calculated. Take "ubuntu10" as an example. As shown in Table 2, because its numerator is 3 and its denominator is 3+2=5, the TF value of "ubuntu10" is 3/5 (i.e., 0.6.).

### 3.1 FCA+HAC clustering

After calculating the TF values of queried keywords, this study obtained all formal concepts using the FCA method and then transformed the formal concepts into formal vectors to calculate the similarity among posts. The definition of concept vector CV is as follows:

```
CV = (v_{k1}, v_{k2}, ..., v_{km}) (2)
```

where k_i represents the ith queried keywords and m is the total number of all queried keywords. Because we believe a queried keyword that was queried five times is more important than a queried keyword that was queried once, TF should be incorporated into the design of Vki. Additionally, because one formal concept may contain multiple articles and each queried keyword may have a different TF value, Vki is redefined as follows where n is the number of objects in the formal concept:

\[ V_{k_i} = \begin{cases} \frac{1}{n} \sum TF \text{ of } k_i, & \text{if } k_i \in B, \\ 0, & \text{if } k_i \notin B. \end{cases} \tag{3} \]

The process of HAC is identical to Jain and Dubes [8].

### 3.2 FCA+SVM

Similar to FCA+HAC, the concept vector CV is identical to Equation (2) and (3). For clustering using SVM, Libsvm [2] was used.

### 3.3 SOM clustering

To use SOM, a feature vector (FV) for each article must be generated. The FV for the blog post d_i is defined as follows:

\[ FV_{da} = (V_{k_1}, V_{k_2}, ..., V_{k_m}) \]

where m is the number of queried keywords, and k_i is the i^th queried keyword and V_{k_i} is redefined as follows:

\[ V_{ki} = \begin{cases} (TF \text{ of } k_i), & \text{if } k_i \in d_a \\ 0, & \text{if } k_i \notin d_a \end{cases}, i = 1 \text{ to } m \tag{4} \]

In this paper, a 1×5 SOM neural network [12] is used.

## 4 Experiments and Analysis

The BC database collected 921 articles from October 7, 2009, through April 1, 2013. According to Yahoo! Directory, the articles were classified into five categories after removing invalid articles and excluding the categories that had fewer than 10 posts. The five categories had a total of 681 posts. Among them, 105 posts were in news and media, 195 posts in entertainment, 155 in computer and Internet, 68 posts in education, and 158 posts in recreation.

The set of keywords extracted from FKRP and the set of queried keywords without using TF/TF in the clustering process were labeled as FKRPki and QKki, respectively. Also, the set of keywords extracted from FKRP and the set of queried keywords that utilized TF/TF in the clustering process were labeled FKRPki+tf and QKki+tf, respectively. To show that it is better to use queried keywords than keywords extracted from
