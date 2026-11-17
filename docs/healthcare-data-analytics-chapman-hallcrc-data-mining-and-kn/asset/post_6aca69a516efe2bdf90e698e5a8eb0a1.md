
[106] Q. Zou, W. W. Chu, C. Morioka, G. H. Leazer, and H. Kangarloo. Indexfinder: a method of extracting key concepts from clinical texts for indexing. AMIA Annu Symp Proc, pages 763–7, 2003.

[107] P. J. Hayes and J. Carbonell. Natural language understanding. Encyclopedia of Artificial Intelligence, pp. 660–77, 1987.

[108] Angel X C and C. Manning. SUTime: A library for recognizing and normalizing time expressions. Language Resources and Evaluation (LREC 2012): Istanbul, Turkey, pp. 3735–40.

## Chapter 8

## Mining the Biomedical Literature

Claudiu Mihăilă
National Centre for Text Mining
University of Manchester
Manchester, UK
claudiu.mihaila@manchester.ac.uk

Riza Batista-Navarro
National Centre for Text Mining
University of Manchester
Manchester, UK
riza.batista@manchester.ac.uk

Noha Alnazzawi
National Centre for Text Mining
University of Manchester
Manchester, UK
noha.alnazzawi@cs.man.ac.uk

Georgios Kontonatsios
National Centre for Text Mining
University of Manchester
Manchester, UK
georgios.kontonatsios@cs.man.ac.uk

Ioannis Korkontzelos
National Centre for Text Mining
University of Manchester
Manchester, UK
ioannis.korkontzelos@manchester.ac.uk

Rafal Rak
National Centre for Text Mining
University of Manchester
Manchester, UK
rafal.rak@manchester.ac.uk

Paul Thompson
National Centre for Text Mining
University of Manchester
Manchester, UK
paul.thompson@manchester.ac.uk

| Section | Page |
|---------|------|
| 8.1 Introduction | 252 |
| 8.2 Resources | 254 |
| 8.2.1 Corpora Types and Formats | 254 |
| 8.2.2 Annotation Methodologies | 256 |
| 8.2.3 Reliability of Annotation | 257 |
| 8.3 Terminology Acquisition and Management | 259 |
| 8.3.1 Term Extraction | 259 |
| 8.3.2 Term Alignment | 260 |
| 8.4 Information Extraction | 263 |
| 8.4.1 Named Entity Recognition | 263 |
| 8.4.1.1 Approaches to Named Entity Recognition | 263 |
| 8.4.1.2 Progress and Challenges | 265 |
| 8.4.2 Coreference Resolution | 265 |
| 8.4.2.1 Biomedical Coreference-Annotated Corpora | 266 |
| 8.4.2.2 Approaches to Biomedical Coreference Resolution | 267 |
| 8.4.2.3 Advancing Biomedical Coreference Resolution | 268 |
| 8.4.3 Relation and Event Extraction | 269 |
| 8.5 Discourse Interpretation | 272 |
| 8.5.1 Discourse Relation Recognition | 273 |
| 8.5.2 Functional Discourse Annotation | 274 |
| 8.5.2.1 Annotation Schemes and Corpora | 275 |
| 8.5.2.2 Discourse Cues | 276 |
| 8.5.2.3 Automated Recognition of Discourse Information | 277 |
| 8.6 Text Mining Environments | 278 |
| 8.7 Applications | 279 |
| 8.7.1 Semantic Search Engines | 279 |
| 8.7.2 Statistical Machine Translation | 281 |
| 8.7.3 Semi-Automatic Data Curation | 282 |
| 8.8 Integration with Clinical Text Mining | 283 |
| 8.9 Conclusions | 284 |
| Bibliography | 286 |

### 8.1 Introduction

Human language is a complex, extremely powerful communication system. While people have an amazing ability to communicate with one another, understanding natural language is a daunting task for computers. The main difficulty is that although natural language provides the ability to signal, it also enables its users to express an infinite number of new meanings. Natural languages are inherently ambiguous, and thus become a problem for computers, which are not able to manage complex contextual situations.

Since the beginning of computational linguistics and natural language processing (NLP), it has been a known fact that scientific sublanguages exhibit specific properties that differentiate them from general language [100]. These differences can be observed at various levels, such as vocabulary, semantic relationships, and, in some cases, even syntax [89], and often require domain-specialized knowledge sources to aid in the performed analysis.

Language is the medium in which, among others, health sciences education, research and practice operate. The language used in this domain, usually referred to as *biomedical language*, has also been studied from the sublanguage point of view [164, 179]. Their findings indicate that biomedical researchers need to be aware of the importance of subdomain variation when considering the practical use of NLP applications.

Another problem lies in the fact that the exponential growth of biomedical literature and the implementation of high-throughput methods for the generation of experimental data require the development of effective technologies for intelligent content creation and management, and for supporting the capture of knowledge, its sharing and re-use. The use of text mining methods for the long-term preservation, accessibility and usability of digitally available resources is a must for biomedical applications relying on evidence from scientific literature. Text mining methods and tools offer novel ways of applying new knowledge discovery methods in the biomedical field. Such tools offer efficient ways to search, extract, combine, analyze, and summarize big textual data, thus supporting researchers in knowledge discovery and generation [5, 41, 155, 255, 325].

Biomedical text mining offers numerous challenges and at the same time opportunities. One of the challenges can be attributed to is the multidisciplinary nature. For example, biologists describe chemical compounds using brand names, while chemists often use less ambiguous IUPAC-compliant names or unambiguous descriptors such as International Chemical Identifiers. While the latter, more precisely identified molecular entities, can be handled with cheminformatics tools, text mining techniques are required to extract less precisely defined entities and their relations from the literature. In addition, to support in-silico research, publicly available databases are needed to find biomedical entities and their interactions [7] from the literature. As the cost of curating such databases is too high, text mining methods offer new opportunities for their effective population, update and integration. The discovery, though, of specific entities and their interactions at different levels of granularity requires the adaptation of tools to different domains. Text mining brings about other benefits to biomedical research by linking textual evidence to biomedical pathways, reducing the cost of expert knowledge validation, and generating hypotheses. Through its discovery of previously unsuspected links, it provides a general methodology to enhance the way biomedical knowledge is organized.

This chapter aims to summarize the active research themes in biomedical text mining. We begin by describing in Section 8.2 the various resources (e.g., corpora) which serve as the sources of domain knowledge and enable the development of text mining methods. An overview of the fundamental tasks of terminology acquisition and management is then provided in Section 8.3. Central to text mining are methods for the automatic distillation of facts from unstructured data in a task known as information extraction. In this work we focus on named entity and event extraction, and discourse interpretation, which are focal points of Sections 8.4 and 8.5, respectively. In Section 8.6, we provide an overview of the different software environments that facilitate the integration of various biomedical text mining tools. Section 8.7 presents a discussion of several applications of text mining which address some of the most pressing biomedical information needs, while Section 8.8 expounds on how biomedical text mining methods can be applied and adapted to the clinical domain. Finally, in Section 8.9, we identify some of the current challenges in biomedical text mining and present prospective means for addressing them with the ultimate goal of advancing this important research field.
