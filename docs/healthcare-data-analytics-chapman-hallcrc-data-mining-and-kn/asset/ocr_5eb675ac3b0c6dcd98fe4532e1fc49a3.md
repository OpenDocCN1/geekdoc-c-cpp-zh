FIGURE 8.1: A sentence annotated with information pertaining to (a) syntax, i.e., parts of speech as defined in the Penn Treebank tag set [277], (b) semantics, i.e., named entities and events, and (c) discourse, i.e., causality.

relations and events. Furthermore, additional effort is required in reconstructing the original source text, even in the rare cases where character offsets have been supplied.

In some corpora, markup languages (e.g., XML, SGML) were exploited to encode annotations. Instances of defined markup language elements that hold annotated information are added to the source document in either an inline or stand-off manner. The former entails interspersing annotations within actual text while the latter leaves the source document untouched by using an indexing mechanism that allows for the elements to be stored separately. GENIA corpus with annotated parts-of-speech [276], named entities [133] and coreferring expressions [75] were encoded in inline XML, whereas GENIA events were stored as standoff XML elements [128]. Other XML-based representations include the generic XML Metadata Interchange (XMI) standard and the biomedically inspired BioC format [49]. While their tree-based model facilitates the storage of hierarchical and structured annotations (e.g., dependency trees, events), markup languages require the development of standards-conforming parsers for processing encoded documents. Due to the specifications of markup languages, it is also not possible to encode annotated text spans with partial intersections.

A much simpler yet flexible way of encoding annotations is by means of stand-off delimiter-separated values (DSV). Like stand-off markup language elements, indexed annotations in DSV formats leave the original text untouched, and can also be highly structured. Moreover, it has the additional flexibility of allowing partially overlapping/intersecting annotations. The increasingly popular BioNLP Shared Task (BioNLP ST) format 3 is one such format.

The last column of Table 8.1 indicates the specific formats employed in encoding the listed biomedical corpora.

# TABLE 8.1: Some Biomedical Corpora and Their Characteristics

| Corpus | Domain | Documents | Annotation | Format |
| :--- | :--- | :--- | :--- | :--- |
| GENETAG [275] | molecular biology | 20,000 sent | entities | s/o DSV |
| CRAFT [12] | genomics | 97 art | entities | s/o XML |
| PennBioIE/CYP[150] | molecular genomics | 1,100 abstr | POS, entities, relations | s/o XML |
| BioNLP REL | molecular biology | 1,210 abstr | entities, relations | s/o DSV |
| GENIA [128] | molecular biology | 2,000 abstr | POS, entities, events | i/f XML |
| BioCause [180] | molecular biology | 19 art | discourse relations | s/o DSV |
| BioScope [307] | radiology & molecular biology | 1,954 rad. rep., 9 art, 1,273 abstr | negation, uncertainty and their scopes | i/f XML |

Notes: s/o = stand-off, i/f = inline. All corpora listed support information extraction.

3 http://2013.bionlp-st.org/file-formats