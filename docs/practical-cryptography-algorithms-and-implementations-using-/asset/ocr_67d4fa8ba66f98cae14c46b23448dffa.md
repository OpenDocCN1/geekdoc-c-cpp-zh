that can be traversed in either direction. DLLs are revisited later in this chapter and are part of the practical application discussed at the end of the chapter.

The terms *word*, *byte*, and *digest* are specific to hashing. The word is normally a 32-bit (4-byte) integer on 32-bit architectures. A hashing method *digests* an arbitrary length input at the grain of byte or word and outputs a hash key. Hashing often involves *bitwise* operations where individual bits of a word are manipulated.

This chapter promised minimum of mathematics. However, some basic notation is necessary. Sets of variables *a*, *b*, and *c* are written as {*a, b, c*} or {*a<sub>i</sub>*} if the set contains *n* values of a parameter *a*. In information theory, the term *universe* can be expressed as a set.

Sequences of *m* values of variable *b* are denoted as <*b*>_m. Sequences are important for data streaming where sequential arrival of input is one of the environmental conditions. In the case of sequences, *m* can also be interpreted as *window size*, given that arrival is normally continuous.

Operators are denoted as functions; that is, the *minimum* of a set is denoted as *min{a, b}*.

# 14.3 The Data Streaming Problem

As mentioned before, data streaming has a relatively small body of literature on the subject. Still, the seminal paper at [14] is a good source for both the background and advanced topics in relation to data streaming. The material at [15] is basically lecture notes published as a 100+–page journal paper and can provide even more insight as well as very good detail on each point raised in this chapter.

This section provides an overview of the subject and presents the theory with its fundamental formulations as well as practical applications and designs. The last subsection presents a summary of current research directions in relation to the core problem.

# 14.3.1 Related Information Theory and Formulations

We start with the universe of size *N*. In data streaming we do not have access to the entire universe; instead, we are limited to the current window of size *m*. The ultimate real-time streaming is when input is read and processed one item at a time, i.e., *m* = 1.