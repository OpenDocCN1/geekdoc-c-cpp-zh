
## 3 Proposed Scheme

To create interlinks between blog articles and DBpedia, we manually categorize articles collected by Blog Connect as the first level of ontology created by DBpedia. Later, we use queried keywords of each article to query DBpedia, and then the results are used to create the ontology tree. Later on, the category is decided according to the created DBpedia ontology. The steps of the proposed scheme are described as follows.

### 3.1 Select articles

We use Blog Connect to collect queried keywords when users visit the blog articles. Generally, if the article meets the queried keywords as its topic, the visit times is high. Thus, the candidate article is picked out while it is with higher visit time. A threshold denoted as $t_{article}$, is used to filter out the un-important articles. That is, the candidate article is selected if its visit time is larger than $t_{article}$. For each candidate article, we collect its corresponding queried keywords. Next, we renew the queried keywords after segmenting the queried keywords using CKIP word segmentation [19]

### 3.2 Query DBpedia and filter articles

The keywords extracted by Step 1 are used to query Wikipedia to get DBpedia resources using SPARQL query language. SPARQL (SPARQL Protocol and RDF Query Language) proposed by W3C is used to retrieve and manipulate data stored in RDF format. RDF format is the form of subject-predicate-object expressions as triples in RDF terminology. Take a SPARQL statement as example, ?person <exampleage> "21", the queried results are returned while the predicate is matched as the condition example:age and object value is 21 in RDF triples.

If the few keywords extracted by a blog article are matched to find the DBpedia resources, the ontology tree built according to DBpedia resource as next step is improper for the blog article. To keep the ontology tree precise for the blog article, the threshold $t_{keyword} = k \times \alpha$ is used to remove the blog article, where k stands for the number of queried keywords in an article, and $0 \le \alpha \le 1$. That is, the ratio of keywords used to find DBpedia resource is lower than $t_{keyword}$, the blog article is removed.

### 3.3 Build ontology tree

The DBpedia resource is queried to belong which category and records the category with rdf:type. The class for each resource in DBpedia ontology is represented by a tree structure and the first level of the class is described by owl:Thing. Next, we integrate the categories and their related occurrence times to build the ontology tree to represent the blog article.

### 3.4 Determine category

The second level of the ontology tree is determined as the categories of each blog article. The category with most occurrence times is treated as the category of the blog article. In general, the occurrence time of the parent category is the sum of occurrence time of it and its child categories. If multiple categories are with the same occurrence times, the number of child nodes is used to determine which category is the best one. We choose the category if its branch of child categories is the minimum. This is because the branch is too complicated to present the category of the article.

## 4 Experiment Results

We obtained 1948 articles from the BC database during 7/1/2011 and 7/31/2014. The categories of each article were manually determined by domain experts. When the opinions of domain experts are not the same, we used ballot for final decision. After manually categorizing the articles, unusable ones (invalid links, homepage of blogs, category pages, etc.) were excluded. The threshold $n_{uncale}$ is set as 30. After filtering, 594 articles are left. The CKIP word segmentation is to segment the queried keywords collected by BC. In addition, Apache Jena is used to build the environment for querying DBpedia datasets.

To observe the different results, we set $\alpha = \{0.1, 0.15, 0.2, 0.25, 0.3, 0.35, 0.4\}$. The experiment used the common Precision to measure accuracy with Equation (1).

$$Precision = n_{match} / n_{total} (1)$$

Here, $n_{total}$ is the number of articles which is left after filtering by $\alpha$ and $n_{match}$ is the number of articles which are categorized into the same categories by not only using the proposed method but also manually categorized by domain experts.

In the experiments, the best precision is 0.65385 when $\alpha$ is set as 0.35 as shown in Table 3. The frequency of queried keyword is considered as the future works because it is significantly related to the accuracies of categories.

## Table 3. Results in different thresholds

| α | Number of articles | Precision |
|---|---|---|
| 0.1 | 130 | 0.54615 |
| 0.15 | 115 | 0.57391 |
| 0.2 | 101 | 0.62376 |
| 0.25 | 87 | 0.64368 |
| 0.3 | 65 | 0.64615 |
| 0.35 | 52 | 0.65385 |
| 0.4 | 41 | 0.63415 |

## 5 Conclusions

To make a comprehensive survey of social website platforms, most of them provide functions as links, tags, customize categories, etc. Many researches proposed the applications on social networks. This paper uses query keywords to represent the title of article, and search the related topics on DBpedia. In the experiment, we found that most keywords in Chinese article cannot be searched in DBpedia because the keywords segmented by Chinese segmentation makes the keywords meaningless. This is exactly the problem our researching team is solving [20]. In addition, the experiment does not consider the times of keywords were queried by users. However, the queried frequency is significantly related to the importance of the keywords for articles. In the future, we are planning to treat the queried frequency as the weight for ontology tree to raise the accuracy of article categorization.

## References

- 1. J. Sobel, "State of the Blogosphere 2010 Introduction," 2010. [Online]. Available: http://technorati.com/blogging/article/state-of-the-blogosphere-2010-introduction/.
- 2. J. Sobel, "State of the Blogosphere 2011: Introduction and Methodology," 2011. [Online]. Available: http://www.1990i.com/archives/tag/state-of-the-blogosphere-2011.
- 3. R. Mirizzi, A. Ragone, T. D. Noia and E. D. Sciascio, Ranking the Linked Data: the case of DBpedia, 2010.
- 4. T. Berners-Lee, "Design Issues-Linked Data," 2007. [Online]. Available: http://www.w3.org/DesignIssues/LinkedData.html.
- 5. C. Bizer, T. Heath and T. Berners-Lee, "Linked data - the story so far," International Journal on Semantic Web and Information Systems, vol. 3, no. 5, pp. 1-22, 2009.
- 6. S. Auer, C. Bizer, G. Kobilarov, J. Lehmann, R. Cyganiak and Z. Ives, "DBpedia: A Nucleus for a Web of Open Data," in ISWC 2007 + ASWC 2007, Busan, Korea, 2007.
- 7. J. L. G. Christian Bizer, A. Sören, B. Christian, C. Richard and H. Sebastian, "DBpedia – A Crystallization Point for the Web of Data," Journal of Web Semantics: Science, Services and Agents on the World Wide Web, pp. 154-165, 2009.
- 8. Y.-H. Chen, E.-L. Lu and T.-Y. Wu, "A Blog Clustering Approach Based on Queried Keywords," in Biometrics and Security Technologies, 2013 International Symposium, 2013.
- 9. J. Gao and W. Lai, "Formal Concept Analysis Based Clustering for Blog Network Visualization," in International Conference on Advanced Data Mining and Applications, 2010.
- 10. J. L. Elías, J. Arguello, J. Callan and J. G. Carbonell, "Retrieval and Feedback Models for Blog Feed Search," in ACM SIGIR Conference, 2008.
- 11. Y. H. Chen, E. J. J. Lu and M. F. Tsai, "Using Queried Keywords or Full-Text Extracted Keywords in Blog Mining," in International Multi Conference of Engineers and Computer Scientists, 2012.
- 12. B. J. Jansen, D. L. Booth and A. Spink, "Determining the User Intent of Web Search Engine Queries," in International Conference on World Wide Web, 2007.
- 13. H. Becker and C. Bizer, "DBpedia Mobile: A Location-Enabled Linked Data Browser," in 1st International Workshop about Linked Data on the Web, 2008.
- 14. P. Mendes, M. Jakob, A. García-Silva and C. Bizer, "DBpedia Spotlight: Shedding Light on the Web of Documents," in 7th International Conference on Semantic Systems, 2011.
