
## 6 Exploring and Analyzing Finite Model Programs

In this chapter we introduce *exploration*, our primary technique for analyzing model programs. Exploration generates a *finite state machine* (FSM) from a model program. The FSM can then be used for visualization, analysis, and offline test generation.

In this chapter we show how model-based analysis reveals the design errors in the reactive system we discussed in Chapter 3, by exploring the model program we developed in Chapter 5, Section 5.7. We explain and demonstrate *safety analysis* that identifies *unsafe* (forbidden) states and *liveness* analysis that identifies *dead states* (where states from which goals cannot be reached). Dead states indicate *deadlocks* (where the program seems to stop running but stops responding to events) or *livelocks* (where the program keeps running but can’t make progress).

In this chapter we also introduce the *mpv* (Model Program Viewer) tool for visualization and analysis, and explain how to use the modeling library features that support analysis.

### 6.1 Finite state machines

In this section we motivate and explain FSMs. Simulation is the most limited and labor-intensive model-based analysis technique because it only considers one run at a time (Chapter 5, Section 5.5). To perform more thorough analyses – to detect the design errors discussed in Chapter 3, for example – we need to consider many different runs. The obvious way would be to code a large number of runs, but this is not a practical solution. In order to get good coverage of program behaviors, we would usually have to code a great many runs, and some would be very long. But the collection of runs would be redundant. The same sequences of actions would appear again and again in different runs, and even within a single run. We use a better representation of behaviors that removes the redundancy, representing a great many runs in a compact way: the FSM. Exploration automatically generates an FSM from a model program.

| Current state | Action (invocation) | Next state |
|---|---|---|
| Topics, WithText, ByMostRecent | ShowTitles() | Topics, TitlesOnly, ByMostRecent |
| Topics, TitlesOnly, ByMostRecent | SortByFirst() | Topics, TitlesOnly, ByFirst |
| Topics, TitlesOnly, ByFirst | SortByMostRecent() | Topics, TitlesOnly, ByMostRecent |
| Topics, TitlesOnly, ByMostRecent | ShowText() | Topics, WithText, ByMostRecent |

To describe a run of a model program, we only need to show the actions (the action method calls). More thorough analyses must use the states as well. When we consider states and actions together, we find that an action often causes a change of state: a *state transition*. FSMs are built up from state transitions, not just actions.

To completely describe each state transition, we must identify the *current state* before the transition, the *next state* after the transition (also called the *target state*), and the action. To completely describe each action, we must show the entire *invocation* (the action name and all of its arguments) and the return value (if there is one).

An FSM is simply a finite collection of state transitions described in this way, along with an identification of the *initial state* where every run begins, and optional *accepting states* where runs are allowed to end (if no accepting states are identified, runs may end in any state). A run is a sequence of state transitions, so any run can define an FSM. But a run is an ordered collection, while an FSM is unordered. It is not necessary to order the FSM because each transition identifies its current and next states.

An FSM can be represented by a state transition table or a state transition diagram. Table 6.1 shows the state transition table that represents the FSM for the successful simulation run of Chapter 5, Section 5.5:

```
ShowTitles(); SortByFirst(); SortByMostRecent(); ShowText();
```

We simply enter a row in the table for each transition in the run, filling in the states and the method calls from the output of the run. An FSM is an unordered collection, so we can put the rows in any order we like. In our tables, we always put the transitions that begin in the initial state in a separate section at the top of the table, separated by a double line. After that, we put all transitions that begin in the same state together in the table. These are just conventions that make the table easy to read; any other order would express the same FSM. Often, rows in our tables appear in a different order than that in which the transitions occur in our example runs.

![](img/7e12713effe728945bb223d2587b52e8_113_0.png)

Figure 6.1. Newsreader scenario FSM: state transition diagram.

Figure 6.1 shows a state transition diagram for the same run. This is another way to represent the same FSM that is shown in Table 6.1. The diagram is a picture of a data structure called a graph, where bubbles called nodes (or vertices) are connected by arrows called links (or arcs or edges). In a state transition diagram, the nodes represent states. The links represent state transitions. Each is labeled by its action (a method invocation). The diagram shows a directed graph because each link points in one direction, from the current state to the next state. We can reconstruct the run from the diagram by following the links. In our diagrams the initial state is usually distinguished by shading.

It is important to understand that the effects of an action only depend on the current state. To compute (or predict) the effects (the next state), it is not necessary to keep track of the history leading up to the current state.

An FSM represents behavior compactly because each transition only occurs once in the FSM, no matter how many times it occurs in the run. In a state transition diagram, each state also appears only once. If the run reaches the same state more than once, the diagram contains loops called cycles. In this example there are cycles through all of the states.

### 6.1.1 Runs and scenarios

We generated our FSM (Table 6.1, Figure 6.1) from a run of our model program. It is also possible to generate runs from an FSM. This is how we do offline test generation.

Each FSM describes every run that can be obtained by traversing a path around the nodes and links in its graph. Here is an informal description of the algorithm for generating one run. Begin in the initial state. In a state that has transitions to next states, choose any one. For example, the middle node in Figure 6.1 has two outgoing transitions, so two choices are available. If we reach a state with no outgoing transitions, the run finishes in that state. Or, if the state has been designated an accepting state, we may choose to finish the run in that state. In this example, we have not designated any accepting states, so every state is considered an accepting state; the run may finish in any state.

We often describe this process in terms of actions, rather than transitions. An action is enabled in a state if it is allowed to begin in that state; otherwise, it is disabled in that state. Every transition out of a state is labeled with one of the actions that is enabled in that state. For example, in the middle node in Figure 6.1, two actions are enabled: SortByFirst and ShowText. The heart of the traversal algorithm can be expressed: in each state, choose an enabled action and execute it.

By this algorithm, we can also obtain the original run we used to define this FSM (from Chapter 5, Section 5.5). We can also obtain many other runs from this same FSM by choosing other transitions (other enabled actions), traversing different paths around the links in the diagram (possibly repeating each cycle many times). For example, the links in the diagram in Figure 6.1 describes many runs that begin

```
ShowTitles(); SortByFirst(); SortByMostRecent(); ShowText(); ...
```

There are many more runs that begin

```
ShowTitles(); ShowText(); ShowTitles(); SortByFirst(); ...
```

And so on. A run obtained by traversing a graph is sometimes called a traversal or an unwinding. A collection of related runs is called a scenario. The entire collection of runs that can be generated from an FSM is called the scenario defined by that FSM.

Traversing an FSM generated by exploration from a model program is our offline test generation technique. Different traversal algorithms can achieve different measures of behavioral coverage (Chapter 8).

### 6.1.2 Scenario FSMs and the true FSM

An FSM whose purpose is to define a scenario is called a scenario FSM. It is possible to define many different scenario FSMs for any model program; each different scenario FSM defines a different collection of runs. There is one FSM that can generate all of the runs of a model program: its true FSM.

When the model program has a small number of states and actions, it is possible to write down its true FSM. Table 6.2 and Figure 6.2 show the state transition table and the state transition diagram, respectively, for the true FSM of our newsreader model program (Chapter 5, Figures 5.4 and 5.5). Notice that the states and transitions in Figure 6.1 also appear in Figure 6.2 (the initial state is shaded in both diagrams). Here in Table 6.2, we use a more compressed format than Table 6.1. We merge several transitions into each row by using X to indicate “don’t care” values in the current state (where any value of particular variable is handled the same way, or is simply ignored) and a dash (–) for “don’t change” values in the next state (where the value of a particular variable is the same as in the current state). It turns out that here this compression results in just one row for each action. Notice that each row in Table 6.1 is also represented (in compressed format) in Table 6.2.
