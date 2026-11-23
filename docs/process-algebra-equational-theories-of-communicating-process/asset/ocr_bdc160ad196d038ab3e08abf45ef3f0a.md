an action-prefix operator \(\tau\dots\) Abstraction, through abstraction operators \(\tau_I\) (for \(I \subseteq A\)), then means the renaming of each occurrence of an action-prefix operation \(a\dots\) with \(a \in I\) into a silent-step prefix operation.

\(\tau_b(a.b.c.1) = a.\tau.c.1\)

and

\(\tau_b(a.1 + b.0) = a.1 + \tau.0.\)

The occurrence of the silent step in the first example can be removed, because it cannot be observed by an external observer in any way, but in the second example it cannot be removed, because it can implicitly be observed via the deadlock resulting from its execution:

\(\tau_b(a.b.c.1) = a.\tau.c.1 = a.c.1\)

and

\(\tau_b(a.1 + b.0) = a.1 + \tau.0 \neq a.1 + 0 = a.1.\)

This chapter formally introduces abstraction and abstraction operators in the process-algebraic framework, and it is investigated when occurrences of silent steps are redundant and can hence be removed.

# 8.2 Transition systems with silent steps

The introduction of silent steps implies that it is necessary to reconsider the semantic framework used throughout this book. This section considers transition systems in which silent steps may occur. The resulting framework is an extension of the operational framework of Chapter 3. In the remainder, assume that \((S, L, \rightarrow, \downarrow)\) is a transition-system space, as defined in Definition 3.1.1. It is assumed that \(\tau\) is a label, i.e., \(\tau \in L\). Based on the observations in the introduction to this chapter, the following intuition can be formulated: if during the execution of a process \(\alpha\) a transition can be taken without discarding any of the options that were present before that transition, then this \(\tau\) transition is redundant and can be removed. Figure 8.1 illustrates this situation. Observe that, assuming silent transitions are not externally visible, the process sketched on the left cannot be distinguished from the process on the right. After execution of the \(a\) action, the process on the left has the possibility of performing a step from \(x\), or after a silent step, a step from \(x\) or \(y\). Assuming that an external observer cannot directly 'see' the silent step, this is equivalent to a process simply choosing between \(x\) and \(y\) as depicted on the right.

From the above discussion and examples, it should be clear that silent actions differ from other actions. This different behavior could potentially be