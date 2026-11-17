
- Polysemy—the same word may have different meanings or senses. For example, the word *lead* can refer to an element or to a part of an electrocardiogram machine.
- Content—words in a document may not reflect its focus. For example, an article describing hypertension may make mention in passing to other concepts, such as *congestive heart failure* (CHF) that are not the focus of the article.
- Context—words take on meaning based on other words around them. For example, the relatively common words *high, blood,* and *pressure,* take on added meaning when occurring together in the phrase *high blood pressure.*
- Morphology—words can have suffixes that do not change the underlying meaning, such as indicators of plurals, various participles, adjectival forms of nouns, and nominalized forms of adjectives.
- Granularity—queries and documents may describe concepts at different levels of a hierarchy. For example, a user might query for *antibiotics* in the treatment of a specific infection, but the documents might describe specific *antibiotics* themselves, such as *penicillin.*

A second purpose of indexing is to build structures so that computer programs can rapidly ascertain which documents use which indexing terms. Whether indexing is by terms in a thesaurus or words, IR systems are feasible only if they can rapidly process a user’s query. A timely sequential search over an indexed text database is infeasible if not impossible for any large document collection. In IR, the usual approach involves the use of inverted files, where the terms are “inverted” to point to all the documents in which they occur. The algorithms for building and maintaining these structures have been used for decades [52]. An inverted file group for a sample document collection as it would be stored on a computer disk is shown in Figure 14.4. The first file is the *dictionary file*, which contains each indexing term along with a number representing how many documents contain

![](img/50a51346ec471db6f667fc996890a01c_502_0.png)

**FIGURE 14.4:** Inverted file structure used by information retrieval systems. Each term in the document collection occurs in the Dictionary File, which has a pointer to the Postings File, which has a pointer to each position of the word in the document in the Postings File. (Copyright, William Hersh)

the term and a pointer to the postings file. The postings file consists of a sequential list of all the documents that contain the indexing term. If it is desired to keep positional information for the indexing term (to allow proximity searching), then the postings file will also contain a pointer to the position file, which sequentially lists the positions of each indexing term in the document. The structure of the position field depends on what positional information is actually kept. The simplest position file contains just the word position within the document, while more complex files may contain not only the word number, but also the sentence and paragraph number within the document.

The final component of inverted files is a mechanism for rapid lookup of terms in the dictionary file. This is typically done by a B-tree, which is a disk-based method for minimizing the number of disk accesses required to find a term in an index, resulting in fast lookup. The B-tree is very commonly used for keys in a DBMS. Another method for fast-term lookup is hashing [52].

Of course, with the need to process millions of queries each minute, just having an efficient file and look-up structure is not enough. Systems must be distributed across many servers in disparate geographic locations. Although the details of its approach are proprietary, Google has published some on how it maintains its subsecond response time to queries from around the globe [8, 29].

## 14.5 Retrieval

There are two broad approaches to retrieval. Exact-match searching allows the user precise control over the items retrieved. Partial-match searching, on the other hand, recognizes the inexact nature of both indexing and retrieval, and instead attempts to return the user content ranked by how close it comes to the user’s query. After general explanations of these approaches, we will describe actual systems that access the different types of biomedical content.

### 14.5.1 Exact-Match Retrieval

In exact-match searching, the IR system gives the user all documents that exactly match the criteria specified in the search statement(s). Since the Boolean operators AND, OR, and NOT are usually required to create a manageable set of documents, this type of searching is often called Boolean searching. Furthermore, since the user typically builds sets of documents that are manipulated with the Boolean operators, this approach is also called set-based searching. Most of the early operational IR systems in the 1950s through the 1970s used the exact-match approach, even though Salton and McGill was developing the partial-match approach in research systems during that time [110]. In modern times, exact-match searching tends to be associated with retrieval from bibliographic and annotated databases, while the partial-match approach tends to be used with full-text searching.

Typically the first step in exact-match retrieval is to select terms to build sets. Other attributes, such as the author name, publication type, or gene identifier (in the secondary source identifier field of MEDLINE), may be selected to build sets as well. Once the search term(s) and attribute(s) have been selected, they are combined with the Boolean operators. The Boolean AND operator is typically used to narrow a retrieval set to contain only documents with two or more concepts. The Boolean OR operator is usually used when there is more than one way to express a concept. The Boolean NOT operator is often employed as a subtraction operator that must be applied to another set. Some systems more accurately call this the ANDNOT operator.

Some retrieval systems allow terms in searches to be expanded by using the wild-card character, which adds all words to the search that begin with the letters up until the wild-card character. This approach is also called truncation. Unfortunately, there is no standard approach to using wild-card characters, so syntax for them varies from system to system. PubMed, for example, allows a single asterisk at the end of a word to signify a wild-card character. Thus, the query word can* will lead to the words cancer and Candid, among others, being added to the search.

### 14.5.2 Partial-Match Retrieval

Although partial-match searching was conceptualized very early, it did not see widespread use in IR systems until the advent of Web search engines in the 1990s. This is most likely because exact-match searching tends to be preferred by “power users” whereas partial-match searching is preferred by novice searchers. Whereas exact-match searching requires an understanding of Boolean operators and (often) the underlying structure of databases (e.g. the many fields in MEDLINE), partial-match searching allows a user to simply enter a few terms and start retrieving documents.

The development of partial-match searching is usually attributed to Salton and McGill [110], who pioneered the approach in the 1960s. Although partial-match searching does not exclude the use of non-term attributes of documents, and for that matter does not even exclude the use of Boolean operators (e.g., [109]), the most common use of this type of searching is with a query of a small number of words, also known as a natural language query. Because Salton’s approach was based on vector mathematics, it is also referred to as the vector-space model of IR. In the partial-match approach, documents are typically ranked by their closeness of fit to the query. That is, documents containing more query terms will likely be ranked higher, since those with more query terms will in general be more likely to be relevant to the user. As a result this process is called relevance ranking. The entire approach has also been called lexical-statistical retrieval.

The most common approach to document ranking in partial-match searching is to give each a score based on the sum of the weights terms common to the document and query. Terms in documents typically derive their weight from the TF*IDF calculation described above. Terms in queries are typically given a weight of one if the term is present and zero if it is absent. The following formula can then be used to calculate the document weight across all query terms:

```
Document weight = \sum_{all query terms} W_{Tq} * W_{Td} (14.8)
```

- WTq—Weight of terms in query
- WTd—Weight of terms in document

This may be thought of as a giant OR or all of all query terms, with sorting of the matching documents by weight. The usual approach is for the system to then perform the same stop word removal and stemming of the query that was done in the indexing process. (The equivalent stemming operations must be performed on documents and queries so that complementary word stems will match.)

One problem with TF*IDF weighting is that longer documents accumulate more weight in queries simply because they have more words. As such, some approaches “normalize” the weight of a document. The most common approach is cosine normalization:

```
Document weight = \frac{\sum_{all query terms} W_{Tq} * W_{Td}}{\sqrt{(\sum_{all query terms} W_{Tq}^2) * (\sum_{all document terms} W_{Td}^2)}} (14.9)
```

- WTq—Weight of terms in query
- WTd—Weight of terms in document

A variety of other variations to the basic partial-matching retrieval approach have been developed. One important addition is relevance feedback, a feature allowed by the partial-match approach, permits new documents to be added to the output based on their similarity to those deemed relevant by the user. This approach also allows reweighting of relevant documents already retrieved to higher positions on the output list. The most common approach is the modified Rocchio equation
