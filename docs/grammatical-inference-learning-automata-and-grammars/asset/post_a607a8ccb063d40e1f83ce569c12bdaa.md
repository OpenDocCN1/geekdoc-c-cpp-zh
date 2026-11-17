
Build your own benchmarks. There are many possible parameters in a grammar learning problem: the presentation, the class of grammars, the criteria for success... This means that there are in some sense more problems than available benchmarks. For a simple initial example, consider the problem of learning finite state automata from positive and negative data. There certainly is one task which consists of trying to learn automata of 500 states from as few strings as possible, but there are many variants of at least as much importance and that will not be tackled by the same techniques. Two examples are: learn when some of the strings are noisy, and learn smaller automata but with an algorithm that never fails.

Solve a real problem. In all cases, solving a new unsolved problem on true data is meaningful. It will convince researchers and engineers that your techniques are capable of working on something else than toy examples. But a specific issue in this case will be that of preprocessing the data, and more importantly, the number of parameters to the problem make it difficult to measure if the proposed technique can be transferred to another problem, or even get close.

Mathematical proofs. Obtaining mathematical convergence results is not only going to be an alternative to the above benchmarking problems. You may also want to be able to say something more than 'seems to work in practice'. Being able to characterise the mathematical properties of a method will allow us to pose conditions, which, if fulfilled, guarantee success in new tasks.

## 1.4 About identification, approximation and in a general sense convergence

Suppose that, inspired by the previous discussion, you come up with some technique that seems to fit a particular problem. That might mean, for example, that you have considered that linear grammars were exactly what you wanted and that the data available consisted of strings. Now what? Is the problem solved? Perhaps you have considered computing the complexity or the run time for your algorithm and you have reached the conclusion that it was correct, and even if you were given a particularly large set of new strings, your algorithm would perform correctly. But what would 'correctly' mean? Notice that if the problem is just about finding some grammar that could fit the data then we could argue that the linear grammar that generates all possible strings is just as good as the candidate you have come up with.

Consider for a more detailed example the learning sample represented in Figure 1.16(a). It is composed of two sets: S+ contains the examples, i.e. the strings supposed to be in the language, and S- contains counter-examples or negative examples, that is, strings that are not in the language. A learning algorithm for deterministic automata could return the machine represented in Figure 1.16(b) or 1.16(c) between the infinity of possibilities, even if we restrict the algorithm to accept the consistent ones only.

What arguments could we come up with to say that the second grammar is better than the first?

| S+ | a,a, b, bb |
|---|---|
| | (a) |
| S- | (a, ab, ba) |
| | (a) |

![](img/95878dcde648d53d16168218a2f181c3_34_0.png)

Fig. 1.16. Two possible solutions to a learning problem.

We may be tempted to say that “in practice” the second one is “better”. Presumably “better” could measure the number of mistakes we could make, when parsing.

An alternative is to come up with some form of “the better grammar is the one which best explains the data”. This would mean that we would have to avoid a grammar that would only explain the data seen so far, so we would be able to generalise, but we would at the same time need to give short descriptions (i.e. derivations) of the data.

Another alternative taking into account both ideas is generally called the minimum description length (MDL) principle: a solution is measured by summing both the size of the grammar and the size of the explanations. A good grammar is therefore one which is small in size and allows us to encode the data in a short way.

Notice that in all these arguments we have decided to measure the quality of the grammar and this should also somehow measure the quality of the learning process, i.e. the capacity to repeat this on a new set of unseen data. This is obviously arguable: why should our algorithm perform well in general if it has done well once? On the other hand, if our algorithm did not do well on one particular task, could it not be because the task was indeed particular or the specific data bad?

All these questions are to be discussed in detail in this book and one way to try to answer these questions involves introducing a target.

### 1.4.1 A target: from induction to inference

By saying that there is a target, and this target is what we are after, we have replaced an induction problem by an altogether different problem, of searching for a target, approximating it or identifying it. But many things have changed and new questions can be raised, as the target itself now is part of the parameters! Indeed the hardness of the learning task can depend on the complexity of the target, and questions linked with teaching (is this particular target teachable?) now make sense.

### 1.4.2 Identification or approximation

Now we have a target, and we are given, in some way still to be made precise, some data to work from. So the question is: how are we going to measure success?

A first school of thought is that success only takes place when the actual target is found. This leads to the elegant concept of identification in the limit: a language is identified when the hypothesis made is perfect. There is going to be room for discussion, because many questions remain:

- Were we lucky? Would the same thing happen if we were given different examples?
- Are we in any sense robust: if we are given more examples after identification, are we not going to change our mind?
- How do we know that we are correct? Or incorrect?
- As infinite languages can certainly not be represented in extenso, some sort of representation scheme will have to be chosen. How does the identification depend on this choice?

A second school of thought consists of saying that we could accept to be a little wrong. As matters stand, we could be a little wrong always or nearly always. Now this is going to oblige us to define some new measure: that of there being a distribution over the strings, and that this distribution is going to allow us to define 'the probability of being wrong'. Again an elegant setting, called PAC learning has been introduced to match this idea.

Both settings have opponents, some of the questions raised by these being: Why should the distribution be stable in time? The fact that we are using our model to classify but probably also to generate could probably change the actual distribution. Is language stable? When a child starts learning a language, this language is going to change with time.

Our feeling is that no paradigm is best. Some fit some situations better; some fit others. The study of a variety of settings is therefore a necessity.

### 1.4.3 Grammars and languages

As languages can be infinite, there is no way we can manipulate them directly: we can only use some representation of languages, typically called grammars. And there is going to be a point in choosing between several possible ways of defining languages.

Let us consider what is often described as the simplest case, that of regular languages. It is well known that these can be generated (by left linear or regular grammars), recognised (by non-deterministic or deterministic finite state automata), and described (by rational expressions).

Another related issue is that if we only have information about a language, then the learning algorithm itself somehow defines (or is related to) some canonical form of grammar.

More generally, these remarks make us define grammatical inference as learning grammars given information about the languages.

### 1.4.4 About being efficient

Once it is admitted that some sort of convergence is needed, we will want to converge efficiently. If we are talking about induction then the issue will be that of taking an appropriate amount of time, when considering the amount of data from which learning should take place.

But if identification or approximation is required then it is reasonable that the harder the language is (or the more complex a grammar is for the given language), the more time (and eventually space) we should be allowed for our task.

There are a number of options for defining variants of fast learning, neither of which should be considered as definitive. The discussion about these will take place in Chapter 7:

- Just asking bluntly for learnability to be achieved from any data in time polynomial in the size of the information is not good enough. There is no way we are going to be sure to have only very useful information.
- In some cases the basic information needed to learn can be too expensive!

## 1.5 Organisation of the manuscript

This book is organised into three parts: the first part describes the objects (strings, automata, grammars ... ), in the second part, we study the convergence criteria, and the third part contains a survey of many algorithms and techniques that can be used.

Chapter 1 is the present Introduction; we have described the field and those surrounding it. The key questions are raised: why prove things, what does grammatical inference mean? What are the typical data for grammatical inference? A number of examples and applications are presented in Chapter 2.

There is an enormous literature on strings. Even if it would have been possible to just refer to the normal and usual text books, it seemed reasonable for the manuscript to be self-contained (as much as possible), to revisit the key definitions and unify the presentation of those results most needed in grammatical inference in our Chapter 3, called Basic stringology. There will be a special focus on topological issues: how do we order strings, how do we compare them? Moreover, the links between string distances and string kernels are explored.

In Chapter 4, called Representing languages, we present the two first levels of the Chomsky hierarchy: regular languages and context-free languages. In both cases we
