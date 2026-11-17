
Finally, in Section 7.6 we briefly talk about the applications of NLP and data mining techniques on clinical text.

## 7.2 Natural Language Processing

NLP emerges from two major disciplines: Linguistics, which focuses on the formal and structural models of the language, and Computer Science, which is concerned with the internal representations of data and efficient processing of the structures. NLP is often considered as a subfield of artificial intelligence (AI) [23]. The Encyclopedia of AI describes NLP as the formulation and investigation of computationally effective mechanisms for communication through natural language [107]. The term natural language is self-explanatory and related to any language used by human other than the programming languages and data representation languages used by the computers. The research in NLP focuses on building computational models for understanding natural language by combining the related techniques such as named entity recognition (NER), relation/event extraction, and data mining.

### 7.2.1 Description

Many problems within NLP apply for both generating and understanding the language; for example, a computer must be able to model morphology (the structure of words) in order to understand a sentence, and a model of morphology is also needed for producing a grammatically correct English sentence, i.e., natural language generator [3]. Research in NLP for clinical domain makes the computers to understand the free-form clinical text for automatic extraction of clinical information. The general aims of clinical NLP understandings include the theoretical investigation of human language to explore the details of language from computer implementation point of view and the more natural man-machine communications that aims at producing practical automated system.

Among the various approaches to NLP for clinical text, the syntactic and semantic language knowledge combined with the heuristic domain knowledge is the most commonly used method. The input for a NLP system is the unstructured natural text from a patient’s medical record that is given to a report analyzer to identify segments and to handle textual irregularities such as tables, domain specific abbreviations, and missing punctuation. The core of the NLP engine is the text analyzer that uses the syntactic and semantic knowledge associated with the domain knowledge to extract information. In text analyzer a syntactic and semantic interpreter captures the respective details and generates a deeper structure such as a constituent tree or dependency tree. The conversion rules or ML algorithms accept this deep structure and encode the clinical information to make it compatible for the database storage. The database handler and inference rules work to generate a processed form from the storage point of view. The stored data in a structured format may be used by an automated clinical application. Figure 7.1 depicts the general workflow of a NLP system for the clinical text.

### 7.2.2 Report Analyzer

The clinical text differs from the biomedical text with the possible use of pseudo tables, i.e., natural text formatted to appear as tables, medical abbreviations, and punctuation in addition to the natural language. The text is normally dictated and transcribed to a person or speech recognition software and is usually available in free-text format. Some clinical texts are even available in the image or graph format [29]. In general, each type of clinical text serves a specific purpose to impose a semantic template on the information present in the text. For example, the radiology report is a primary means of communication between a radiologist and the referring physician. However, the data is required to be in a structured format for the purposes of research, quality assessment, interoperability, and decision support systems. As a result, NLP processing techniques are applied to convert the unstructured free-text into a structured format. Numerous NLP applications require preprocessing of the input text prior to the analysis of information available. The first and foremost task of report analyzer is to preprocess the clinical input text by applying NLP methodologies. The major preprocessing tasks in a clinical NLP include text segmentation, text irregularities handling, domain specific abbreviation, and missing punctuations [81].

![](img/50a51346ec471db6f667fc996890a01c_246_0.png)

FIGURE 7.1: General workflow of a NLP system.

### 7.2.3 Text Analyzer

Text analyzer is the most important module in clinical text processing that extracts the clinical information from free-text and makes it compatible for database storage. The analyzer is meant to perform an automatic structuring of clinical data into predefined sections in addition to text processing and extraction of clinical information [29]. An initial preprocessing of the text is necessary to map the medical concepts in narrative text to an unstructured information management architecture (UMLS) Metathesaurus [12]. The UMLS (http://www.nlm.nih.gov/research/umls/) is the most commonly employed application for a concept extraction pipeline. The components in the pipeline are tokenization, lexical normalization, UMLS Metathesaurus look-up, and concept screening and medical subject heading (MeSH) conversion [47] as described below:

- Tokenization component splits query into multiple tokens.
- Lexical normalization component converts words to their canonical form.
- UMLS Metathesaurus look-up for concept screening.
- Semantic grouping of UMLS concepts.
- Mapping of the screened concepts to MeSH headings.

The syntactic and semantic interpreter component of the text analyzer generates a deeper structure such as constituent or dependency tree structures to capture the clinical information present in the text. While each of these tree structures have marked advantages in processing the free-form text, a combination of tree structures with ML algorithms such as support vector machines (SVM) and word sequence kernels achieves high effectiveness [75]. The conversion rules or ML algorithms encode the clinical information from the deep tree structures. An advantage of the rule-based approach is that the predefined patterns are expert-curated and are highly specific. However, the sensitivity of rule-based approach is usually low because of the incompleteness of the rules. The rule set or pattern templates are therefore not always applicable to other data they are not developed for [3]. One alternative to this limitation is to develop more sophisticated ML approaches for encoding information from clinical text. However, the requirement of a gold-standard training dataset is a constraint in ML algorithms [51]. The database handler and inference rules component generates a processed form of data from the database storage.

### 7.2.4 Core NLP Components

Research in NLP for clinical domain makes the computers understand the free-form clinical text for automatic extraction of clinical information. The general aims of clinical NLP understandings include the theoretical investigation of human language to explore the details of language from computer implementation point of view and the more natural man-machine communications that aims at producing a practical automated system. Due to the complex nature of the clinical text, the analysis is carried out in many phases such as morphological analysis, lexical analysis, syntactic analysis, semantic analysis, and data encoding (Figure 7.2).

### 7.2.4.1 Morphological Analysis

This is the process of converting a sentence into a sequence of tokens that are mapped to their canonical base form (e.g. cures = cure + s). This is the first stage of processing the input text in most of the NLP systems to reduce the number of words/tokens needed for the lexical analysis. An alternate approach is to implement a POS tagger to identify syntactic POS of the words and possibly their canonical forms.

### 7.2.4.2 Lexical Analysis

The words or phrases in the text are mapped to the relevant linguistic information such as syntactic information, i.e., noun, verb, adverb, etc., and semantic information i.e., disease, procedure, body part, etc. Lexical analysis is achieved with a special dictionary called a lexicon, which provides the necessary rules and data for carrying out the linguistic mapping. The development of maintenance of a lexicon requires extensive knowledge engineering and effort to develop and maintain. The National Library of Medicine (NLM) maintains the Specialist Lexicon [13] with comprehensive syntactic information associated with both medical and English terms.

### 7.2.4.3 Syntactic Analysis

The word “syntax” refers to the study of formal relationships between words in the text. The grammatical knowledge and parsing techniques are the major key elements to perform syntactic
