+   - Language modelling is another task: the goal is to build a model with which the probability of the next word in a sentence can be estimated.
+   - A more complex task is that of predicting if two words are semantically related (synonyms, holonyms, hypernyms...)

# ## 2.1.1 Language model learning

In several tasks related to natural language, it is necessary to choose between different plausible (lexically, or even grammatically) phrases. For example, these may be transcriptions of some acoustic sequence in a speech recognition task or candidate translations of a text. In order to choose between these candidates one would like to propose the sentence which seems to be most likely to belong to the intended language. Obviously, there would also be an acoustic score, or a word-by-word score, and perhaps other elements to take into account.

For example, when using an automatic translation system, we may have to translate the sentence: 'Il fait beau et nous voulons nous baigner'. Candidate translations may be:

+   - It makes beautiful and we want us swim
+   - It is beautiful and we want to swim
+   - He is beautiful and we want to swim

Each of these translations may come with a score corresponding to the individual translations of each individual word. What is needed now is to compute a score reflecting whether the sentence seems to be English or not.

A language model can give us a score of likeliness of transcription. It allows us to somehow know the score of each sequence inside a language. This can be obtained through having an estimation of the distribution of all sentences in the chosen language.

A very successful technique is to use a window over a corpus to count which sequences of length n occur often. By simply counting these occurrences we obtain n-grams. These can be then used to predict the next word or to give a weight to a sentence.

An interesting alternative is to learn probabilistic automata. This line of research has been followed by a number of researchers. Some algorithms are described in Chapter 16.

Natural language processing (NLP) is a very active research field. The task is to build models that can be used at the semantic level in order to understand and create natural language. In this field a natural cooperation between linguists and computer scientists can take place. Between the issues addressed here we have the important question of language acquisition: How does a young child learn his or her first language? The basic model studied is often that of learning from text and will be explored in Chapter 8.

Another specific point is that it is never of use to learn regular languages as they do not correspond to good models for natural language. Even if there are arguments against context-free languages, these are usually preferred. We will explore this question in Chapter 15.