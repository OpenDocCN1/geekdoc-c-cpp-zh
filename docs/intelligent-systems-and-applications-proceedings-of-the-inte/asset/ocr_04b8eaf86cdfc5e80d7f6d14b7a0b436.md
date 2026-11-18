| Name | Label | Domain | Range |
|---|---|---|---|
| abstract | has abstract | owl:Thing | xsd:string |
| birthDate | birth date | Person | xsd:date |
| activeYear | active year | Artist | xsd:string |

| Attribute | Value |
|---|---|
| dbpedia-owl:abstract | Chinese contents: 阿講 ( David Tao . 1969年 7月11日 - ) , 本名陶喆 , 臺灣著名歌手。 (English translation: David Tao who was born in 7, Nov. 1969. His original name is Shih-Zhong Tao, who is a famous singer in Taiwan.) |
| rdf:type | owl:Thing dbpedia-owl:Agent dbpedia-owl:Person dbpedia-owl:Artist |
| rdfs:label | David Tao |
| dbpedia-owl:activeYear | 1997-present |

At the end of September, 2011, there are more than 3.64 million entities in DBpedia dataset, including 416 thousand people, 526 thousand places, 106 thousand discs, 60 thousand movies, 175 thousand types of computer games, 169 thousand organizations, 183 thousand species, 5400 kinds of disease, and 97 types of language version. These data are not only adopted by BBC, Reuters and New York Times, but also treated as the index of search engine, such as Google and Yahoo.

# 2.3 Create links

LOD aims to transform raw data on the Internet into structure data (RDF) containing URL. Web users can explore new information through links between URLs. To display relationships between data, a common way is visualized graph. For instance, in Paged Graph Visualization [17], it transforms RDF data into graph-format visualization. After users choose a start node, its direct links show up and users search the interested data through the links. It takes time on searching interested data, and the data linked by users themselves might arise some mistakes of data recognition[18]. If the data can be linked all possible related dataautomatically, it will promote the query effectiveness.

# DBpedia spotlight

DBpedia spotlight[14] allows users to enter a paragraph of text, and then it extracts the keywords of this paragraph. Next, the similarity between the extracted keywords