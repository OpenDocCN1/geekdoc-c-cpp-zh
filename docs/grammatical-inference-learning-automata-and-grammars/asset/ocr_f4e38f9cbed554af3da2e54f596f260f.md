Another related issue is that if we only have information about a language, then the learning algorithm itself somehow defines (or is related to) some canonical form of grammar.

More generally, these remarks make us define grammatical inference as learning grammars given information about the languages.

# ## 1.4.4 About being efficient

Once it is admitted that some sort of convergence is needed, we will want to converge efficiently. If we are talking about induction then the issue will be that of taking an appropriate amount of time, when considering the amount of data from which learning should take place.

But if identification or approximation is required then it is reasonable that the harder the language is (or the more complex a grammar is for the given language), the more time (and eventually space) we should be allowed for our task.

There are a number of options for defining variants of fast learning, neither of which should be considered as definitive. The discussion about these will take place in Chapter 7:

+   - Just asking bluntly for learnability to be achieved from any data in time polynomial in the size of the information is not good enough. There is no way we are going to be sure to have only very useful information.

+   - In some cases the basic information needed to learn can be too expensive!

# ## 1.5 Organisation of the manuscript

This book is organised into three parts: the first part describes the objects (strings, automata, grammars ... ), in the second part, we study the convergence criteria, and the third part contains a survey of many algorithms and techniques that can be used.

Chapter 1 is the present Introduction; we have described the field and those surrounding it. The key questions are raised: why prove things, what does grammatical inference mean? What are the typical data for grammatical inference? A number of examples and applications are presented in Chapter 2.

There is an enormous literature on strings. Even if it would have been possible to just refer to the normal and usual text books, it seemed reasonable for the manuscript to be self-contained (as much as possible), to revisit the key definitions and unify the presentation of those results most needed in grammatical inference in our Chapter 3, called Basic stringology. There will be a special focus on topological issues: how do we order strings, how do we compare them? Moreover, the links between string distances and string kernels are explored.

In Chapter 4, called Representing languages, we present the two first levels of the Chomsky hierarchy: regular languages and context-free languages. In both cases we