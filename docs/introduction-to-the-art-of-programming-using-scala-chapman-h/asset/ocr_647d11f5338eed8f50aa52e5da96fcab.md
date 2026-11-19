# 30.1.3 Context-Sensitive Grammars

The next step up the hierarchy removes the limitation that choice of production can not depend on what is around the non-terminal. The general form of the rule is $\alpha B \gamma \rightarrow \alpha \gamma \beta$, where $\alpha$, $\beta$, and $\gamma$ are all arbitrary strings of terminals and non-terminals and are potentially empty. Note that the $\alpha$ and $\beta$ are not really involved in the production. Instead, they simply limit when the production can be applied.

Context-sensitive grammars are significantly harder to work with than context-free grammars and the number of applications that require context-sensitivity is fairly limited. For that reason, we will not go into any detail on their usage.

# 30.1.4 Recursively Enumerable Grammars

The most powerful class of grammars in the Chomsky hierarchy is the set of recursively enumerable grammars. There are no restrictions on the productions of these grammars. You can have anything on the left-hand side produce whatever you want on the right-hand side. The truly remarkable thing about this class of grammars is that it is a full model of computation. Anything that is computable, in the theoretical sense of the Turing machine or the lambda calculus, can be computed with a properly designed recursively enumerable grammar.

This brief introduction to Chomsky grammars and the Chomsky hierarchy serves as a foundation for the rest of this chapter. However, it is a much broader topic and interested readers should do a bit more exploration of the topic. If nothing else, a proper course on the theory of Computer Science should cover these topics in significantly greater detail than has been presented here.

# 30.2 Regular Expressions

The theoretical underpinnings of Computer Science are extremely important for a variety of reasons, and they play a significant role in major developments in the field. However, the primary focus of this book is on the development of problem solving and programming skills. For that reason, we now turn our focus to the more practical applications of grammars and languages, beginning with regular expressions.

As the name implies, regular expressions are related to regular grammars. They provide a simple mechanism for matching and parsing text. As with regular grammars, they have their limitations. They are still quite powerful and for the problems they are good at, they can make life a whole lot easier.

Regular expressions are typically written as strings with a particular format where certain characters have special meaning. They are used by quite a few different tools, including some that you have been using for a while now. Both `grep` and the search feature of `vi` make use of regular expressions. Their tight integration into the programming language Perl was a significant part of why many people used that language for small text processing tasks. Even the `split` method we have been using on strings uses regular expressions.

While most of the aspects of regular expressions are fairly uniform, there are some features that differ from one implementation to another. Regular expressions in Scala are supported by the `scala.util.matching.Regex` class and companion object and they are built on top of the Java implementation in `java.util.regex`. The following subsections will go through a number of the major features of regular expressions. For a more definitive