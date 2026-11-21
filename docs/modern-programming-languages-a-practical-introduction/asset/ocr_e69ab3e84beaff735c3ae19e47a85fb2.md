# # Chapter 21
# Cost Models

![](bbox=[0.16, 0.14, 0.42, 0.83])

# ## 21.1 Introduction

Suppose X is a Prolog list of a hundred integers. Which is faster: adding a new element to the front of the list or adding it to the rear? That is, which goal will be computed faster: `X = [1 | X]` or `append(X, [1], Y)`?

Experienced Prolog programmers know that adding a new element to the front of a list is much faster than adding it to the rear. This kind of information is rarely explicit in the language definition, but it is an important part of every competent programmer's expertise. Every experienced programmer has a *cost model* of the language—a mental model of the relative costs of various operations. Cost models are the subject of this chapter.

This chapter is concerned only with relative costs, not absolute costs. No programmer has a mental model so accurate that he or she can predict how many nanoseconds it will take to execute a given piece of code. For one thing, such models are extremely complex. To model absolute costs accurately, you would have to take into account the behavior of the language system, the operating system, the processor, the memory system—really, the whole comput-