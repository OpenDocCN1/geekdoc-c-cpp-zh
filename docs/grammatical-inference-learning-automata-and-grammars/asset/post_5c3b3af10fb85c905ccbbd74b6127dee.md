
Pitt & Warmuth, 1988, 1993). For a survey one can read the books on learning theory (Kearns & Vazirani, 1994, Natarajan, 1991).

Computational biology has offered challenging problems to grammatical inference scientists. There are certainly different reasons for this: the importance of the data, and the difficulty to humanly manipulate it. Yasubumi Sakakibara’s survey (Sakakibara, 1997) is a good starting point for researchers interested in these questions. The problems to be solved involve prediction (Abe & Mamitsuka, 1997) and modelling (Jagota, Lyngeø & Pedersen, 2001, Sakakibara et al., 1994). The idea of combining probabilistic context-free grammars and n-gram models (Salvador & Benedict, 2002) helps to deal with long-term and short-term dependencies. Alvis Brazma’s work on regular expressions and pattern languages is another direction (Brazma, 1997, Brazma & Cerans, 1994, Brazma et al., 1998).

Computational linguistics has been an important field for grammatical inference. Not only did Noam Chomsky introduce the key notions for formal language theory but he started asking the questions in terms of discovering grammars. For an introduction of grammatical inference for linguists, see (Adriaans & van Zaanen, 2004). But syntactic structures themselves don’t convince most linguists who have been attempting to use more complex constructions, with richer possibilities for the manipulation of semantics. Makoto Kanazawa’s book (Kanazawa, 1998) can be used as a starting point.

Another issue, closer to statistics, is that of language modelling (Goodman, 2001), with some theoretical questions presented in (McAllester & Schapire, 2002). Language models arise whenever disambiguation is needed. As such the task of building a language model (or the dual task of using the model) is thus to be seen as a sub-task, or tool in important fields like automatic translation (Ferrer, Casacuberta & Juan-Ciscar, 2008), speech recognition or natural language processing. The possibilities of grammatical inference here were guessed long ago (Baker, 1979, Feldman, 1972), but the more statistical approaches (Charniak, 1993, 1996) have so far been the better ones. Nevertheless work building language models for speech recognition (Chodorowski & Miclet, 1998, García et al., 1994, Thollard, 2001, Thollard, Dupont & de la Higuera, 2000) has allowed the introduction of several important ideas. Some grammatical inference systems are actually proposed to build context-free grammars for computational linguists (Adriaans & Vervoort, 2002, van Zaanen, 2000).

Grammatical inference, as an independent field, has developed through the organisation of the international colloquium on grammatical inference (Adriaans, Fernau & van Zaanen, 2002, Carrasco & Oncina, 1994, de Oliveira, 2000, Honavar & Slutski, 1998, Miclet & de la Higuera, 1996, Paliouras & Sakakibara, 2004, Sakakibara et al., 2006). Between the surveys we include (de la Higuera, 2005, Sakakibara, 1997).

The introductory example we propose throughout Section 1.2 is adapted from work by David Carmel and Shaul Markovitch (Carmel & Markovitch, 1998a, 1999), who in a series of papers try to learn such strategies and also analyse the exploration-exploitation issues.

When we described the different data grammatical inference had been tested on, we mentioned graphs. The very few works about learning graph grammars (López & Sempere, 1998, Oates, Doshi & Huang, 2003) use formalisms that can be found in theoretical computer science literature (Courcelle, 1991, Moshah, 1996).

The ideas developed in the section about the hardness of grammatical inference have been partially introduced in (de la Higuera, 2006a). For the discussion about the relationship between identification and teaching, one can read (de la Higuera, 1997, Goldman & Kearns, 1995, Goldman & Mathias, 1996).

## The data and some applications

> Errors using inadequate data are much less than those using no data at all.
> 
> Charles Babbage

> It is a capital mistake to theorise before one has data.
> 
> Sir Arthur Conan Doyle, *Scandal in Bohemia*

Strings are a very natural way to encode information: they appear directly with linguistic data (they will then be words or sentences), or with biological data. Computer scientists have for a long time organised information into tree-like data structures. It is reasonable, therefore, that trees arise in a context where the data has been preprocessed. Typical examples are the parse trees of a program or the parse trees of natural language sentences.

Graphs will appear in settings where the information is more complex: images will be encoded into graphs, and first-order logical formulae also require graphs when one wants to associate a semantic.

Grammatical inference is a task where the goal is to learn or infer a grammar (or some device that can generate, recognise or describe strings) for a language and from all sorts of information about this language.

Grammatical inference consists of finding the grammar or automaton for a language of which we are given an indirect presentation through strings, sequences, trees, terms or graphs.

As what characterises grammatical inference is at least as much the data from which we are asked to learn, as the sort of result, we turn to presenting some possible examples of data.

### 2.1 Linguistic data and applications

In natural language processing tasks, huge corpora are constructed from texts that have appeared in the press, been published on the web or been transcribed from conversations. A small but representative example is as follows:

En un lugar de la Mancha, de cuyo nombre no quiero acordarme, no ha mucho tiempo que vivía un hidalgo de los de lanza en astillero, adarga antigua, rocín flaco y galgo corredor. Una olla de algo más vaca que carnero, salpicón las más noches, duelos y quebrantos los sábados, lantejas los viernes, algún palomino de añadidura los domingos, consumían las tres partes de su hacienda. El resto della concluían sayo de velarte, calzas de velludo para las fiestas, con sus pantuflos de lo mesmo, y los días de entresemana se honraba con su vellorí de lo más fino.

**Primera parte del ingenioso hidalgo don Quijote de la Mancha** (The beginning of Don Quijote, by Cervantes)

The text can sometimes be tagged with various degrees of information. Sometimes, the tagging actually gives us the structure of the text, in which case, instead of learning from strings the task will more probably consist of learning from bracketed strings which correspond to trees. A typical parse tree is represented in Figure 2.1. A corresponding tagged sentence might be (NP John)(VP (V hit) (NP (Det the) (N ball))). Trees found in tree banks are transcriptions of natural text that has been tagged and archived in view of better analysis. The syntactic structure is supposed to help the semantic manipulation.

A number of tasks can be described in computational linguistics. These include the following, in the case where what we are given is raw text.

- A first task can consist of associating with each word in a sentence its grammatical role. This is called part-of-speech tagging.
- In order to get a better bracketing of a sentence, the brackets are named, corresponding to their type (noun phrase, verb phrase). The goal is to find the border of these chunks. The task is usually called chunking or shallow parsing.
- The task called named entity recognition consists of labelling words into categories, for example Person or Location.
- Semantic role labelling aims to give a semantic role to the syntactic constituents of a sentence. It will therefore go one step further than chunking.

![](img/95878dcde648d53d16168218a2f181c3_43_0.png)

Fig. 2.1. Parse tree for the sentence John hit the ball.

- Language modelling is another task: the goal is to build a model with which the probability of the next word in a sentence can be estimated.
- A more complex task is that of predicting if two words are semantically related (synonyms, holonyms, hypernyms...)

#### 2.1.1 Language model learning

In several tasks related to natural language, it is necessary to choose between different plausible (lexically, or even grammatically) phrases. For example, these may be transcriptions of some acoustic sequence in a speech recognition task or candidate translations of a text. In order to choose between these candidates one would like to propose the sentence which seems to be most likely to belong to the intended language. Obviously, there would also be an acoustic score, or a word-by-word score, and perhaps other elements to take into account.

For example, when using an automatic translation system, we may have to translate the sentence: 'Il fait beau et nous voulons nous baigner'. Candidate translations may be:

- It makes beautiful and we want us swim
- It is beautiful and we want to swim
- He is beautiful and we want to swim

Each of these translations may come with a score corresponding to the individual translations of each individual word. What is needed now is to compute a score reflecting whether the sentence seems to be English or not.

A language model can give us a score of likeliness of transcription. It allows us to somehow know the score of each sequence inside a language. This can be obtained through having an estimation of the distribution of all sentences in the chosen language.

A very successful technique is to use a window over a corpus to count which sequences of length n occur often. By simply counting these occurrences we obtain n-grams. These can be then used to predict the next word or to give a weight to a sentence.

An interesting alternative is to learn probabilistic automata. This line of research has been followed by a number of researchers. Some algorithms are described in Chapter 16.

Natural language processing (NLP) is a very active research field. The task is to build models that can be used at the semantic level in order to understand and create natural language. In this field a natural cooperation between linguists and computer scientists can take place. Between the issues addressed here we have the important question of language acquisition: How does a young child learn his or her first language? The basic model studied is often that of learning from text and will be explored in Chapter 8.

Another specific point is that it is never of use to learn regular languages as they do not correspond to good models for natural language. Even if there are arguments against context-free languages, these are usually preferred. We will explore this question in Chapter 15.
