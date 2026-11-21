# # 10
# Building More Robust Systems

> > When one has finished building one’s house, one suddenly realizes that in the process one has learned something that one really needed to know in the worst way – before one began.
> > —Friedrich Nietzsche

# ## 10.1 Introduction

The four previous chapters have outlined 21 meta-algorithmic patterns, which are meant to provide a system architect with a set of tools to use on any suitable intelligent system problem. These patterns are mapped against the background of four primary and eight secondary domains. If all 21 × 12 = 252 combinations of {meta-algorithmic pattern, domain} were described in this book, it would not only exceed the book’s targeted length several times over but also miss the point entirely. Building more robust systems is—and likely always will be—a combination of skill and art. The purpose of Chapter 6 was to provide the raw skills for the task; that is, the fundamental meta-algorithmic patterns. Chapters 7–9 were meant to provide examples of the art: how meta-algorithmic patterns may be deployed for specific tasks. Hopefully, these comprise Nietzsche’s “something” that needed to be known before we began building the system.

In this chapter, the three forms of parallelism—by task, by component, and especially by meta-algorithm—are used to build more robust systems. Here, as in previous sections, there is no attempt to cover all of the possible ground. Rather, this chapter is meant to show how a “sense” for knowing which parallel approaches are likely to improve system metrics—cost, performance, accuracy, and/or robustness, for example—can be learned through practice. Five different example topics are considered here: (1) summarization, (2) cloud systems, (3) mobile systems, (4) scheduling, and (5) classification.

# ## 10.2 Summarization

# ### 10.2.1 Ground Truthing for Meta-algorithms

As the previous chapters have made clear, the application of meta-algorithms to information extracting tasks often relies on the existence of proper ground truthing (training) data.