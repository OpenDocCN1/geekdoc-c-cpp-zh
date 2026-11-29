
![](img/6ea6e31db55f4232776e312caa41a33e_685_0.png)

Figure 770.13: How preview benefit is affected by word frequency. The bottom line denotes the time needed to complete the familiarity check, the middle line the completion of lexical access, and the top line when the execution of the eye movement triggered by the familiarity check occurs. Based on Reichle, Pollatsek, Fisher, and Rayner.[1192]

![](img/6ea6e31db55f4232776e312caa41a33e_685_1.png)

Figure 770.14: Example case of EMMA's control flow. Adapted from Salvucci.[1216]

## 2.1.3 EMMA

EMMA [1216] is a domain-independent model that relates higher-level cognitive processes and attention shifts with lower-level eye movement behavior. EMMA is based on many of the ideas in the E-Z model and uses ACT-R[37] to model cognitive processes. EMMA is not specific to reading and has been applied to equation-solving and visual search.

The spotlight metaphor of visual attention, used by EMMA, selects a single region of the visual field for processing. Shifting attention to a new visual object requires that it be encoded into an internal representation. The time, \(T_{enc}\), needed to perform this encoding is:

```
\(T_{enc} = K(-\log f_i)e^{k\theta_i}\) (770.1)
```

where \(f_i\) represents the frequency of the visual object being encoded (a value between 0.0 and 1.0), \(\theta_i\) is its visual angle from the center of the current eye position, and \(K\) and \(k\) are constants.

The important components of this model, for these coding guidelines, are the logarithmic dependency on word frequency and the exponential decay based on the angle subtended by the word from the center of vision.

## 2.2 Individual word reading (English, French, and more?)

When presented with a single word, or the first word in a sentence, studies have found that readers tend to pick an eye fixation point near the center of that word. The so-called preferred viewing location is often toward the left of center. It had been assumed that selecting such a position enabled a reader to maximize information about the letters in the word (fixating near the center would enable a reader to get the most information out of their eye’s available field of view). Clark and O’Regan[240] performed a statistical analysis of several English word corpuses and a French word corpus. They assumed the reader would know the first and last letters of a word, and would have a choice of looking anywhere within a word to obtain information on more letters. (It was assumed that reliable information on two more letters would be obtained.)

Knowing only a few of the letters of a word can create ambiguity because there is more than one, human language, word containing those letters at a given position. For instance, some of the words matched by s*al****d include *scattered*, *spattered*, and *stationed*. The results (see Figure 770.15) show that word ambiguity is minimized by selecting two letters near the middle of the word. Clark and O’Regan do not give any explanation for why English and French words should have this property, but they do suggest that experienced readers of these two languages make use of this information in selecting the optimal viewing position within a word.

There are a number of experimental results that cannot be explained by an eye viewing position theory based only on word ambiguity minimization. For instance, the word frequency effect shows that high-frequency words are more easily recognized than low-frequency words. The ambiguity data shows the opposite effect. While there must be other reading processes at work, Clark and O’Regan propose that ambiguity minimization is a strong contributor to the optimal viewing position.

The need to read individual identifiers in source code occurs in a number of situations. Developers may scan down a list of identifiers looking for:
- (1) the declaration of a particular identifier (where it is likely to be the last sequence of letters on a line)
- (2) a modification of a particular identifier (where it is likely to be the first non-space character on a line)

If developers have learned that looking at the middle of a word maximizes their information gain when reading English text, it is likely this behavior will be transferred to reading source code. Identifiers in source code are rarely existing, human language, words. The extent to which experienced developers learn to modify their eye movements (if any modification is necessary) when reading source code is unknown. If we assume there is no significant change in eye movement behavior when encountering identifiers in source code, it is possible to estimate the immediate information available to a developer to first seeing an identifier. Knowing this information makes it possible to select identifier spellings to minimize ambiguity with respect to other identifiers declared in the same program. This issue is discussed elsewhere.

Calculating the ambiguity for different positions within C source code identifiers shows (see Figure 770.16) that the ambiguity is minimized near the center of the identifier and rises rapidly toward the end. However, there is a much smaller increase in ambiguity, compared to English words, moving toward the beginning of the identifier. Why English speakers and developers (the source code used for these measurements is likely to be predominantly written by English speakers but not necessarily native speakers) should create words/identifiers with this ambiguity minimization property is not known.

If native-English speakers do use four letters worth of information to guide identifier lookup, will they be misled by their knowledge of English words? Of the 344,000 unique identifiers (41.6% contained between 5 and 11 characters) in the .c files, only 0.45% corresponded to words in the CLAWS list of 65,000 words. The letter pattern count shows the words containing a total of 303,518 patterns, to which the list of identifiers added an additional 1,576,532 patterns. The identifiers contained letters that matched against 166,574 word patterns (9.5% for center pair) and matched against 608,471 patterns that were unique to identifiers (8.1% center pair).

These results show that more than 80% of letter patterns appearing in identifiers do not appear in English words. Also, identifier letter patterns are three times more likely to match against a pattern that is unique to identifiers than a pattern that occurs in an English word. In most cases developers will not be misled into thinking an English word because four-letter patterns in identifiers do not frequently occur in English words.

## 2.3 White space between words

The use of white space between tokens in source code is a controversial subject. The use of white space is said to affect readability, however that might be measured. The different reasons a developer has for reading source code, and the likely strategies adopted are discussed elsewhere.

Is the cost of ownership of source code that contains a space character, where permitted, between every identifier and operator/punctuator 770.2 less than or greater than the cost of ownership of source code that does not contain such space characters? This subsection discusses the issues; however, it fails to reach a definitive conclusion.

Readers of English take it for granted that a space appears between every word in a text. This was not always the case. Spaces between words started to be used during the time of Charlemagne (742–814); however, as late as the seventeenth century there was still some irregularity in how spaces were used to separate letters, [137]. The spread of Latin to those less familiar with it, and the availability of books (through the introduction of the printing press) to people less skilled in reading, created a user-interface problem. Spaces between words simplified life for occasional users of Latin and improved the user friendliness of books for intermittent readers. The written form of some languages do not insert spaces between words (e.g.,

770.2 In some cases a space character is required between tokens; for instance, the character sequence const int would be treated as a single identifier if the space characters were not included.
