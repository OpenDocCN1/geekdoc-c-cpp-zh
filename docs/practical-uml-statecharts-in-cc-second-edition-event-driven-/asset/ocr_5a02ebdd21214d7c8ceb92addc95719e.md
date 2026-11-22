machine is in a leaf state that is contained in a composite state (which is possibly contained in a higher-level composite state, and so on), all the composite states that either directly or transitively contain the leaf state are also active. Furthermore, because some of the composite states in this hierarchy might have orthogonal regions, the current active state is actually represented by a tree of states starting with the single top state at the root down to individual simple states at the leaves. The UML specification refers to such a state tree as state configuration [OMG 07].

![](bbox=[0.15, 0.28, 0.9, 0.49])

# Figure 2.9: State roles in a state transition.

In UML, a state transition can directly connect any two states. These two states, which may be composite, are designated as the main source and the main target of a transition. Figure 2.9 shows a simple transition example and explains the state roles in that transition. The UML specification prescribes that taking a state transition involves executing the following actions in the following sequence [OMG 07, Section 15.3.1.3]:

+   1. Evaluate the guard condition associated with the transition and perform the following steps only if the guard evaluates to TRUE.
+   2. Exit the source state configuration.
+   3. Execute the actions associated with the transition.
+   4. Enter the target state configuration.

The transition sequence is easy to interpret in the simple case of both the main source and the main target nesting at the same level. For example, transition T1 shown in Figure 2.9 causes the evaluation of the guard g() ; followed by the sequence of actions: a() ; b() ; t() ; c() ; d() ; and e() , assuming that the guard g() evaluates to TRUE.