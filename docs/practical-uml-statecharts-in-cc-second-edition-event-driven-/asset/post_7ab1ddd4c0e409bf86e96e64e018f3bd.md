
If you know how to code a flowchart, you already know how to implement guards and choice pseudostates. Flowcharts map easily to plain structured code and are therefore straightforward to implement in those techniques that give you explicit choice of the target of a state transition, such as the nested switch statement, the State design pattern, and the QP FSM implementation. Conditional execution is harder to use in the traditional state-table representation because the rigidly structured state table explicitly specifies the targets of state transitions. The solution presented in Section 3.4.1 solves this problem by removing the “next-state” from the table and pushing the responsibility for changing states into the action functions.

A guard specified in the UML expression [guard()/action ...] maps simply to the if statement if (guard()) { action(); ...}. A choice pseudostate has one incoming transition segment and many outgoing segments guarded by nonoverlapping guard expressions. This construct maps simply to chained if-else statements: if ([guard1()]) { action1(); } else if ([guard2()]) { ... } and so on.

## 3.7.4 Implementing Entry and Exit Actions

The traditional nonhierarchical FSMs can also reap the benefits of a guaranteed initialization of the state context through entry actions and a guaranteed cleanup in the exit actions. The lack of hierarchy vastly simplifies the problem, but at the same time it makes the feature much less powerful.

One way of implementing entry and exit actions is to dispatch reserved signals (e.g., Q_ENTRY_SIG and Q_EXIT_SIG) to the state machine. As shown in Listing 3.7, upon detecting a state transition, the state machine dispatch() operation sends the Q_EXIT_SIG signal to the source state and then sends the Q_ENTRY_SIG signal to the target state.

## 3.8 Summary

The standard implementation techniques and their variations discussed in this chapter can be freely mixed and matched to provide a continuum of possible trade-offs. Indeed, most of the implementations of state machines that you can find in the literature seem to be variations or combinations of the three fundamental techniques: the nested switch statement, the state table, and the object-oriented State design pattern. In this chapter, I provided concrete, executable code, and for each fundamental technique, I discussed the consequences of its use as well as some of the most common variations.

One particular combination of techniques, which is part of the QP framework, deserves special attention because it offers an optimal combination of good performance and a small memory footprint. As you will see in Chapter 4, it can be extended to hierarchical state machines (HSMs).

In all techniques, state machines tend to eliminate many conditional statements from your code. By crisply defining the state of the system at any given time, state machines require that you test only one variable (the state variable) instead of many variables to determine the mode of operation (recall the Visual Basic calculator example from Chapter 2). In all but the most basic approach of the nested switch statement, even this explicit test of the state variable disappears as a conditional statement. This coding aspect is similar to the effect of polymorphism in OOP, which eliminates many tests based on the type of the object and replaces them with more efficient (and extensible) late binding.

## Hierarchical Event Processor Implementation

> ... the cost of adding a feature isn't just the time it takes to code it. The cost also includes
> the addition of an obstacle to future expansion.... The trick is to pick the features that don't fight
> each other.
> — John Carmack

Chapter 2 introduced UML statecharts as a very effective way of getting around
the state-explosion problem that plagues the traditional "flat" state machines.
The particularly valuable innovation of UML state machines in this respect is the
concept of state nesting, because it allows reusing behavior across many states
instead of repeating the same actions and transitions over and over again.
Hierarchical nesting of states lets you get new behavior almost for free by inheriting all
of what is common from the superstates. It lets you define new states rapidly by
difference from existing states rather than create every state from scratch each time.
Needless to say, formalism like this is a godsend to the developers of event-driven
software, because only state hierarchy makes the whole state machine approach truly
applicable to real-life problems.

That is, the concept of the hierarchical state machine (HSM) is a true blessing only if it
is easy enough to implement in a mainstream programming language, which for
embedded systems developers means C. As a visual formalism, HSMs have been
intended primarily for automatic code generation by specialized CASE tools (see
Section 2.3.13). However, direct manual coding of HSMs isn't really any harder than
coding the traditional nonhierarchical FSMs, especially when you use a generic hierarchical event processor that transparently handles all the intricacies of the UML state machine execution semantics.

This chapter describes such a generic hierarchical event processor called QEP, which is part of the QP event-driven framework. We already used the QEP event processor in Section 3.6 of Chapter 3 for implementing traditional “flat” FSMs. Here I describe how this technique can be generalized to support HSMs without sacrificing its good characteristics.

I begin with describing the structure of QEP, explaining both the C and C++ versions. Later in the chapter, I summarize the steps required to implement the calculator HSM designed in Chapter 2. I then provide some guidelines for using the QEP event processor in practice to avoid common pitfalls. I conclude with the instructions for porting and configuring QEP for various processors and compilers.

## 4.1 Key Features of the QEP Event Processor

QEP is a generic, efficient, and highly portable hierarchical event processor that you can use in any event-driven environment, such as GUI systems, computer games, or real-time embedded (RTE) systems. QEP makes every effort to be compliant with the UML specification [OMG 07], but it cannot really implement the entire bulky UML state machine package. Instead, the QEP design strategy is to supply just enough (but not more) of truly essential elements to allow building basic UML-compliant state machines directly and support the higher-level UML concepts only as design patterns. The main features of QEP are:

- Full support for hierarchical state nesting.
- Guaranteed entry/exit action execution on arbitrary state transition topology.
- Full support of nested initial transitions.
- Highly maintainable and traceable boilerplate state machine representation in C or C++, in which every state machine element is mapped to code precisely, unambiguously, and exactly once. This is in contrast to many automatic code generation techniques that often “flatten” the state hierarchy, which breaks traceability by repeating the same transitions and actions in many states.

> **NOTE**
> 
> The direct, precise, and unambiguous mapping of every state machine element to code contribute to the excellent traceability of the QEP HSM implementation technique. The traceability from requirements through design to code is essential for mission-critical systems, such as medical devices or avionic systems.

- Extremely small RAM/ROM footprint. A state machine object requires only one function pointer in RAM. On the ARM Cortex-M3 processor, the hierarchical state machine code requires about 600 bytes whereas the simpler "flat" finite state machine takes only about 120 bytes of code space (ROM).
- No RAM required for representing states and transitions—the number of states is limited only by code space (ROM).
- Fully reentrant event processor code with minimal stack requirements.
- Support for events with arbitrary parameters.
- Easy to integrate with any event queuing and dispatching mechanism—for example, simple event-loop, a GUI system like Windows, or an event-driven framework like QP.
- Very clean source code passing strict static analysis with PC-Lint.
- Source code 98 percent compliant with the Motor Industry Software Reliability Association (MISRA) Guidelines for the Use of the C Language in Vehicle-Based Software (MISRA 98).
- Documentation, application examples, and ports to various compilers are available online.
- Q-SPY software tracing instrumentation for unprecedented observability, controllability, and testability (see Chapter 11).

> **NOTE**
> 
> In Chapter 5, you will see how to realize event deferral, orthogonal regions, and transitions to history as state design patterns that build on top of the basic QEP implementation described in this chapter.
