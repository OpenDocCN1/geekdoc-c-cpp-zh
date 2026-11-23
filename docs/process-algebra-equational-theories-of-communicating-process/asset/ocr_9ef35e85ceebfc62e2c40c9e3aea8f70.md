# ## 5.1 Introduction

Section 4.6 has introduced operators for describing unbounded processes. The collection of unbounded processes that can be described using the syntax presented so far is, however, still very limited. For example, it is not possible to describe the process given as a transition system in Figure 5.1: it executes an action $a$ followed by a $b$ any number of times before continuing with the execution of $c$. To extend the expressiveness of the algebraic framework developed up to this point, so that it is possible to describe more realistic processes, this chapter investigates the notion of recursion.

![](bbox=[0.28, 0.54, 0.55, 0.66])

Fig. 5.1. Transition system that cannot be described by a process term so far.

**Example 5.1.1 (Coffee machine)** Consider a simple coffee machine that operates as follows: after the insertion of a quarter by a client, a cup of coffee is dispensed. A description of such a coffee machine (called $SCM$) could be given as follows:

```
$SCM = quarter.coffee.1,$
```

where the atomic action $quarter$ represents the insertion of a quarter and the atomic action $coffee$ represents the handing out of coffee. An objection to