# # 7 Formalizing Concurrency, Distribution, and Mobility

In this chapter, concluding part I, we provide a comprehensive comparison between the four theoretical models we have presented. We will discuss and compare properties of the \(\pi\) calculus, the actor model, the join calculus, and mobile ambients, side by side, such as their expressive power, synchronous vs. asynchronous communication, shared vs. distributed memory, fairness, model of concurrency, model of distribution, model of mobility, and reasoning techniques. An open research direction is investigating whether it is possible to create a uniform framework to model concurrency, distribution, and mobility with the expressive qualities and reasoning capabilities of all these formal models.

Section 7.1 discusses ontological commitments in the models including synchrony of communication and state encapsulation. Section 7.2 illustrates the expressiveness of the models by showing corresponding encodings of Turing-complete languages. Section 7.3 considers key semantic properties of the models including composability, fairness, and explicit support for distribution and mobility. Section 7.4 discusses theories developed to support reasoning about programs expressed in these models. Finally, section 7.5 refers to additional literature for formal proofs and further reading.

# ## 7.1 Ontological Commitments

# ### 7.1.1 Synchronous or Asynchronous Communication

Communication between concurrency units—such as processes, actors, or join calculus atoms—can be *synchronous*, where multiple concurrency units evolve simultaneously in a single time step, or *asynchronous*, where the *output* action can happen in a time step and the *input* action can happen at a later time in a separate time step.

The \(\pi\) calculus uses *synchronous* communication as its most fundamental means of interprocess communication. For example, in the expression

```
\(\bar{a}x.P | a(y).Q,\)
```