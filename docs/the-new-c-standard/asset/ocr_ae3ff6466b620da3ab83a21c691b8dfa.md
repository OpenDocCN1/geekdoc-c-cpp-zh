translator support, the selection of the operations to execute in parallel being chosen dynamically by the processor (i.e., the latest members of the Intel x86 processor family[688]). Other vendors have introduced processors that operate on more than one data value at the same time, using the same instruction (known as SIMD, Single Instruction Multiple Data —pronounced sim-d). For such processors operations on arrays in a loop need not occur an element at a time; they can be performed 8, 16, 32, or however many parallel data operations are supported, elements at a time. Such processors require that translators recognize those situations where it is possible to perform the same operation on more than one value at the same time. SIMD processors used to be the preserve of up-market users, who could afford a Cray or one of the myriad of companies set up to sell bespoke systems. They are starting to become available as single-chip coprocessors for special embedded applications.[1481]

A description of how arithmetic operations are performed on integer and floating-point operands at the hardware level is given in Hennessey.[570]

# Coding Guidelines

During almost all of human history, natural language has been used purely in a spoken form. The need to generate and comprehend sequences of words in realtime, using a less-than-perfect processor (the human brain), restricted the complexity of reliable communication. Realtime communication also provides an opportunity for feedback between speaker and listener, allowing content to be tailored for individual consumption.

It is often said that C source code is difficult to read. This is a special case of a more general observation. Most material created by people who are untrained in communicating ideas in written form is difficult to read. The written form of communication is not constrained by the need to be created in realtime, does not offer the opportunity for immediate feedback, and may have a readership that is not known to the author. An additional contribution to the unreadability of source code is that it is often written by people who consider themselves to be communicating with a computer rather than communicating with another person. Writers of C statements have the time needed to write complex constructs and the specifications they are given to work from are often complex. Duplicating this complexity often requires less effort than creating a simplified representation (i.e., copying can require less effort than creating).

A study by Miller and Isard[952] investigated subjects' ability to memorize sentences that varied in their degree of embedding. The following sentences are written with increasing amounts of embedding (the parse tree of two of them is shown in Figure 940.2).

+   1. She liked the man that visited the jeweler that made the ring that won the prize that was given at the fair.
+   2. The man that she liked visited the jeweler that made the ring that won the prize that was given at the fair.
+   3. The jeweler that the man that she liked visited made the ring that won the prize that was given at the fair.
+   4. The ring that the jeweler that the man that she liked visited made won the prize that was given at the fair.
+   5. The prize that the ring that the jeweler that the man that she liked visited made won was given at the fair.

The results showed that subjects' ability to correctly recall wording decreased as the amount of embedding increased, although their performance did improve with practice.

Other studies of reader's performance with processing natural languages have found the following:

+   • People have significant comprehension difficulties when the degree of embedding in a sentence exceeds two.[125]