
![](img/95878dcde648d53d16168218a2f181c3_50_0.png)

Fig. 2.8. Parse tree for a small program.

![](img/95878dcde648d53d16168218a2f181c3_50_1.png)

Fig. 2.9. SLD-tree.

There are many difficulties in the task: the encoding of the data is one, the usual noise one can find is another. But, more than anything else, one should notice that the richness of representation of the logic programs is much stronger than that of regular (or even context-free) languages. A number of added biases have therefore to be used if something interesting is wanted.

### 2.4.2 Information extraction: automatic wrapper generation

The quantity of structured data available today due to the exponential growth of the World Wide Web introduces a number of challenges to scientists interested in grammatical inference. HTML and XML data appear as text, but the text is well bracketed through a number of tags that are either syntactic (HTML) and give indications as to how the file should be represented, or semantic (XML).

Here is a small piece from an XML file:

```
<book>
<chapter>
<name>Introduction</name>
<length>25 pages</length>
<description>
Motivations about the book
</description>
<exercises>0</exercises>
</chapter>
<chapter>
<name>The Data</name>
<length>18 pages</length>
<description>
Describe some cases where the data is made of strings
</description>
<exercises>0</exercises>
</chapter>
<chapter>
<name>Strings and Languages</name>
<length>35 pages</length>
<description>
Definition of strings and stringology
</description>
<exercises>23</exercises>
</chapter>
</book>
```

Between the many problems when working with these files, one can aim to find the grammar corresponding to a set of XML files.

One very nice application in which grammatical inference has been helpful is that of building a wrapper automatically (or semi-automatically). A wrapper is supposed to take a web page and extract from it the information for which it has been designed. For instance, if we need to build a mailing list, the wrapper would find in a web page the information that is needed. Obviously, the wrapper will work on the code of the web page: the HTML or XML file. Therefore, grammatical inference of tree automata is an obvious candidate.

Another feature of the task is that labelling the examples is cumbersome and can be noisy. The proposal is to do this on the fly, through an interaction between the system and the user. This will justify in part the rising interest in active learning methods.

## 2.5 Other situations

### 2.5.1 Time series

Time series (Figure 2.10) describe (numerical) data over time. As these data are usually not symbolic, an effort of discretisation has to be made before using them as strings. In many cases, the time series depends on a variety of factors. This interdependence usually makes grammatical inference techniques less reliable for problems linked with such data.

### 2.5.2 Music pieces and partitions

Music (Figure 2.11) can be represented by strings in many ways, depending on the sort of encoding one uses, in knowing if one is directly transcribing analogue signals or just re-encoding a partition. The pitches and lengths of the notes will be the symbols of the alphabet.

Strings allow us to structure the information along just one axis. An extension used in many fields inside computer science is by means of trees. We mathematically define trees and terms in Section 3.3. Music can be seen as a language with each piece being represented by notes, the encoding of which corresponds to the characters in the alphabet.

A number of problems are of interest: creating models for a composer or a style, clustering composers and classifying new pieces of music.

![](img/95878dcde648d53d16168218a2f181c3_52_0.png)

Fig. 2.10. Time series. (Courtesy of Wikipedia. Used under the GNU Free Documentation License)

![](img/95878dcde648d53d16168218a2f181c3_53_0.png)

![](img/95878dcde648d53d16168218a2f181c3_53_1.png)

![](img/95878dcde648d53d16168218a2f181c3_53_2.png)

![](img/95878dcde648d53d16168218a2f181c3_53_3.png)

Fig. 2.11. Music.

The question of polyphony is also crucial as the melody on its own does not give us all the information we may want.

This is a field where, typically, probabilistic automata have been learnt, not so much because of their capacity to adapt as because of the fact that they can then be used to compose new pieces. Probabilistic automata are studied in Chapter 5, and some learning algorithms that have been used on musical style recognition tasks are presented in Chapter 16.

### 2.5.3 Robotics

An autonomous robot may need to construct a representation of the space in which it is moving. For this purpose it may move around the room and use its captors. One should note that there usually is no reset: the robot will not suddenly get lifted and put back into its original position to start a new experiment! But we are in a setting where all the prefixes of the string are meaningful, so the situation is somehow close to the preliminary example from game theory we have explored in this chapter.

The learning is usually said to be active. This setting is explored in Chapter 9.

### 2.5.4 Chemical data

Chemical data are usually represented as graphs. But for many reasons, chemists have proposed linear encodings of these graphs. Two formal chemistry languages can be seen as examples.

The first, simplified molecular line entry specification (SMILES) is defined as a context-free language. The strings corresponding to molecules are mostly unambiguous.

The second language is called the IUPAC international identifier. It allows us to define in the same string various phenomena within the molecule. An example is drawn in Figure 2.12.

In both cases, three-dimensional information corresponding to the molecules is encoded into the strings.

### 2.5.5 User modelling

One may consider the question of trying to anticipate a user's needs by comparing the sequence of steps the user is following with prototypes that have been previously learned. This enables the system to anticipate the user's needs and desires, which may be a good commercial strategy.

A typical case corresponds to following a web user's navigation patterns. The actual graph of the website is known, and the goal is to predict the next page the user will require. Cache management or commercial strategy can be two reasons to want to do this.

The data will be strings, but an enormous amount of noise may be present: following an individual user who may be using proxies and caches of all types or even having a cup of coffee in the middle of his or her session is not a simple task, especially if privacy issues (which are essential to consider here) are taken into account.

![](img/95878dcde648d53d16168218a2f181c3_54_0.png)

Fig. 2.12. SMILES string corresponding to cubane: C12C3C4C1C5C4C3C25.

### 2.5.6 Ethology and others

Along with the other tasks on which grammatical inference techniques have been tried, we can mention some strange ones like ethology (bird-songs, but also mating behaviour of flies), learning computer programming language dialects for reverse engineering, or analysis of a driver's fuel consumption!

## 2.6 Conclusions of the chapter and further reading

The use of grammatical inference for computational linguistic tasks can be researched independently; the historic links can be found in Noam Chomsky's PhD (Chomsky, 1955), and, between the surveys linking the fields of grammatical inference and computational linguistics one can find (Adriaans & van Zaanen, 2004, Nowak, Komarova & Niyogi, 2002). The use of transducers (Mohri, 1997), of Markov models (Saul & Pereira, 1997) or of categorial grammars (Adriaans, 1992, Costa Florêncio, 2003, Kanazawa, 1998, Tellier, 2005) can be studied elsewhere. Neural networks have also been applied in this setting (Collobert & Weston, 2008).

Tree bank grammars have been used for some time (Charniak, 1996). Language acquisition is studied mainly by linguists. A point of view closer to that of grammatical inference can be found in (Becerra-Bonache, 2006, Becerra-Bonache and Yokomori, 2004). Language modelling is a task studied by many authors. Andres Stolcke's approach (Stolcke, 1994) is probably the first using probabilistic finite state machines for this.

Automatic translation has used automata called transducers for some time now (Alshawi, Bangalore & Douglas, 2000a, 2000b). Complex systems have attempted to use syntactic methods relying on transducers instead of just statistical information (Amengual et al., 2001, Casacuberta & Vidal, 2004).

Many algorithms for the task of learning transducers for automatic translation have been developed in Spain (Castellanos, Galiano & Vidal, 1994, Castellanos et al., 1998, Oncina, 1998, Oncina & Varó, 1996, Vilar, 2000). Transliteration has been investigated via learning of edit distance weights (Pouliquen, 2008).

Other questions relating to language technologies in which grammar learning issues are raised include acoustics (Castro & Casacuberta, 1996, Vidal et al., 1988) and morphology (Roark & Sproat, 2007, Wang & Acero, 2002).

The number of works dealing with formal language approaches to computational linguistics is high. To keep the list short, let us mention the work of Alvis Brazma (Brazma, 1997, Brazma & Cerns, 1994) on learning regular expressions and pattern discovery in biosequences (Brazma et al., 1998). Work on the many questions that lead from this can be found in (Lyngsø, Pedersen & Nielsen, 1999, Sakakibara, 1997, Sakakibara et al., 1994, Salvador & Benédi, 2002, Wang et al., 1999).

In pattern recognition the work on strings and trees and grammatical representations has taken place in subcommunities (typically the structural and syntactic pattern recognition working groups) (Bunke & Sanfeliu, 1990, Fu, 1974, Fu & Booth, 1975, García & Vidal,
