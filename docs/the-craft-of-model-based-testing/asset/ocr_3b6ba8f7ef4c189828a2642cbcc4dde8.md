# # Chapter 7

# # Statecharts

David Harel had two goals when he developed Statecharts: he wanted to devise a visual notation that combined the ability of Venn diagrams to express hierarchy and the ability of directed graphs to express connectedness [Harel 1988]. Taken together, these capabilities provide an elegant answer to the “state explosion” problem of ordinary finite state machines. The result is a highly sophisticated and very precise notation that is supported by commercially available CASE tools, notably the StateMate system from IBM. Statecharts are now the control model of choice for the Unified Modeling Language (UML) from the Object Management Group. (See www.omg.org for more details.) Much of Section 7.1 is taken directly from [Jørgensen 2009].

# ## 7.1 Definition and Notation

Definition: A Statechart is a hierarchical directed graph (S, T, R, In, Out), where

+   - S is a set of states
+   - T is a set of transitions
+   - R is a set of orthogonal regions
+   - In is a set of inputs
+   - Out is a set of outputs

Subject to the following conventions:

+   - States may contain substates
+   - States may contain orthogonal regions