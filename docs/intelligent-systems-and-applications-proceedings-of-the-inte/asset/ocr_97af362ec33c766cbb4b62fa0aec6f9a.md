# ## 3 Proposed Scheme

To create interlinks between blog articles and DBpedia, we manually categorize articles collected by Blog Connect as the first level of ontology created by DBpedia. Later, we use queried keywords of each article to query DBpedia, and then the results are used to create the ontology tree. Later on, the category is decided according to the created DBpedia ontology. The steps of the proposed scheme are described as follows.

# ### 3.1 Select articles

We use Blog Connect to collect queried keywords when users visit the blog articles. Generally, if the article meets the queried keywords as its topic, the visit times is high. Thus, the candidate article is picked out while it is with higher visit time. A threshold denoted as $t_{article}$, is used to filter out the un-important articles. That is, the candidate article is selected if its visit time is larger than $t_{article}$. For each candidate article, we collect its corresponding queried keywords. Next, we renew the queried keywords after segmenting the queried keywords using CKIP word segmentation [19]

# ### 3.2 Query DBpedia and filter articles

The keywords extracted by Step 1 are used to query Wikipedia to get DBpedia resources using SPARQL query language. SPARQL (SPARQL Protocol and RDF Query Language) proposed by W3C is used to retrieve and manipulate data stored in RDF format. RDF format is the form of subject-predicate-object expressions as triples in RDF terminology. Take a SPARQL statement as example, ?person <exampleage> "21", the queried results are returned while the predicate is matched as the condition example:age and object value is 21 in RDF triples.

If the few keywords extracted by a blog article are matched to find the DBpedia resources, the ontology tree built according to DBpedia resource as next step is improper for the blog article. To keep the ontology tree precise for the blog article, the threshold $t_{keyword} = k \times \alpha$ is used to remove the blog article, where k stands for the number of queried keywords in an article, and $0 \le \alpha \le 1$. That is, the ratio of keywords used to find DBpedia resource is lower than $t_{keyword}$, the blog article is removed.

# ### 3.3 Build ontology tree

The DBpedia resource is queried to belong which category and records the category with rdf:type. The class for each resource in DBpedia ontology is represented by a tree structure and the first level of the class is described by owl:Thing. Next, we integrate the categories and their related occurrence times to build the ontology tree to represent the blog article.