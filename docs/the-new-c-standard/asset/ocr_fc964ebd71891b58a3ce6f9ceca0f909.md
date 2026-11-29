# ## 6.5.3.2 Context free methods

The advantage of using existing sources of word associations, such as dictionaries, is the large amount of information they provide about general word associations. The disadvantages with using these sources of information is that the word associations they contain may not include specific, technical uses of words or even have some of the words being analyzed. The availability of large volumes of written text on the Internet has shown that the primary definitions given to words in dictionaries are often not the definitions commonly used in this material (although publishers are starting to produce dictionaries[260] based on measurements of common word usage). Also a human-written dictionary in computer readable form may not be available (the calculations for the original thesaurus study[982] were done by hand because online material was not available to the authors).

The following are some of the studies that have used context-free methods:

+   - A study by Kozima and Furugori[780] used a subset of the Longman Dictionary of Contemporary English[888] (LDOCE) to build a semantic network. This dictionary uses a small (2,851 words) vocabulary to express the meanings of all the other words (more than 56,000) it defines. 792.15 This semantic network was used to calculate the similarity between words using spreading activation.

Later work by Kozima and Ito[781] made context-sensitive measurements by performing what they called adaptive scaling of the semantic space. They gave the example of [car, bus] having the context vehicle and being closely associated with taxi, railway, airplane, and so on, while [car, engine] had the context components of a car and were closely associated with tire, seat, headlight, and so on. A change of context usually resulted in a change of distance between the same word pair.

+   - Ellman[394] created a tool to detect lexical chains (constructs used in calculating text similarity) in large texts, with the intent of extracting a representation of its meaning. Various kinds of semantic relations between the words classified in Roget's Thesaurus (a thesaurus is intended as an aid in finding words that best express an idea or meaning, while a dictionary explains the meaning of words) were used to compute lexical chains between pairs of words appearing in the texts.

# ## 6.5.3.3 Semantic networks

A semantic network consists of a set of nodes with connections, and arcs, between them. The nodes representing concepts and the arcs denoting relationships between the nodes (concepts) they connect.

WordNet[792,16,425] is a semantic network whose design was inspired by current psycholinguistic theories of human lexical memory. It organizes English nouns, verbs, adjectives, and adverbs into synonym sets (synsets), each expressing one underlying lexical concept (see Table 792.20). Edmonds[384] provides a detailed discussion (and a computational model) of the fine-grained meanings of near synonyms and the differences between them. For instance, all of the WordNet noun synsets are organized into hierarchies. At the top of the hierarchies are the following nine abstract concepts called unique beginners:

Table 792.20: WordNet 2.0 database statistics.

| Part of Speech | Unique Strings | Synsets | Total Word-sense Pairs |
|---|---|---|---|
| Noun | 114,648 | 79,689 | 141,690 |
| Verb | 11,306 | 13,508 | 24,632 |
| Adjective | 21,436 | 18,563 | 31,015 |
| Adverb | 4,669 | 3,664 | 5,808 |
| Total | 152,059 | 115,424 | 203,145 |

792.15 This feature, along with the publisher making it available to researchers for a small fee, has made LDOCE widely used by language researchers.