
"b". The second test case is to add two "b"s and then delete two "b"s. This is an FSM that represents these two test cases:

```
FSM(0,AcceptingStates(S(1,2),S(2,4)),
Transitions[t(0,Test(1),S(1,0)), t(S(1,0),Add("b"),S(1,1)),
t(S(1,1),Delete("b"),S(1,2)),
t(0,Test(2),S(2,0)), t(S(2,0),Add("b"),S(2,1)),
t(S(2,1),Add("b"),S(2,2)),
t(S(2,2),Delete("b"),S(2,3)),
t(S(2,3),Delete("b"),S(2,4)))]
```

In this case Test is an internal action symbol. The purpose of the Test(k) action is to select the test case that performs k add operations followed by k delete operations. The action Test(k) is itself not related to any operation that the IUT must perform.

Cleanup actions. Another classification of tester actions that is commonly used in on-the-fly testing is to mark certain actions as cleanup actions. The purpose of a cleanup action is to help to drive the model program into an accepting state to finish off a test run. After the desired number of steps has been reached in a test run, but the strategy is not yet in an accepting state, then only cleanup actions are enabled. This part of the test execution algorithm has been omitted in Figure 12.7. In the bag example, Delete should be marked as a cleanup action symbol, but not Add.

## 12.5.4 More on strategies

Implementing a particular strategy is the most flexible way of creating a customized on-the-fly testing algorithm.

Sampling. The technique that was illustrated in Section 12.4 uses a particular sampling algorithm. There are many different ways to implement similar algorithms that may, for example, keep more tester state and use other criteria besides rewards to select actions. One may, for example, assign penalties to certain actions or action paths in order to avoid failures that have already been discovered. This is useful if on-the-fly testing is used as a stress testing tool that can run millions of test runs. In that case it is desirable not to run into the same error over and over again.

Using action weights to match operational profiles. Another technique that can be implemented with a custom strategy is the use of decrementing action weights. The idea is the following. Let us for simplicity assume that all actions are without parameters, the idea can be generalized for actions with parameters, or it can be applied to action symbols only by ignoring the parameters. Imagine that there is a weight associated with each action that is initially some positive number. When an action is selected the corresponding weight is decremented by one. If, in a given state, the enabled actions are \(a_1, \dots, a_k\) with weights \(w_1, \dots, w_k\), then an action \(a_i\) is not selected if \(w_i = 0\), \(a_i\) is selected with probability \(w_i / (w_1 + \dots + w_k)\), otherwise. A useful analogy is with a box of colored marbles. Each action corresponds to a particular color and selecting an action corresponds to removing one randomly chosen marble from the box. This continues until the box is empty. This is a powerful and computationally cheap technique to produce test runs where weights are chosen in a way that matches a certain operational profile.

### Using groupings for pruning

A further technique that is a powerful way to deal with complex state is to use state or transition groupings. Suppose that each model state is mapped to an abstract value called a group label that characterizes some interesting properties of that state. The grouping function can, for example, be a coverage function. The grouping function may also be predicate abstraction in which case the group label is a sequence of Boolean values, or it may be a function that takes a sequence to a set. The idea is to dynamically keep track of all group labels encountered during test execution; an action that leads to a new group is prioritized over an action that does not. Here the driving factor is coverage of new groups, and the search space is pruned accordingly. The same idea can be applied to transitions.

## 12.6 Exercises

- 1. Correct the faulty bag implementation and rerun `ct` on it.
- 2. The custom strategy shown in Section 12.4 chooses an action with maximum reward. Implement another `SelectAction` method that chooses an action with probability that is *proportional* to the reward.
- 3. Implement a strategy for decrementing action weights discussed in Section 12.5.4. In order to assign initial weights to actions, use state properties.
- 4. Implement a strategy that records for each transition \((s_i, a, s_j)\) an abstract transition \(g(s_1), g(a), g(s_2))\), where \(g\) is a grouping function; use `GetHashCode` for \(g\). If in a given state, there are enabled actions that transition to states in new groups, select one of those actions randomly, otherwise choose any action randomly.
- 5. A state \(s\) is *partially explored* if there exists an unexplored action that is enabled in \(s\). A state \(s\) is *interesting* either if it is *partially explored* or if there exists an explored path from \(s\) to a partially explored state. Implement a strategy that gives priority to actions that lead to interesting states.

## 13 Further Reading

There are many existing formal methods that support modeling and analysis with complex state, including Alloy (Jackson, 2006), ASMs (Gurevich, 1995; Börger and Stärk, 2003), B (Abrial, 1996), Promela (Holzmann, 2004), TLA (Lamport, 2002), Unity (Chandy and Misra, 1988), VDM (Fitzgerald and Larsen, 1998), and Z (Woodcock and Loomes, 1989; Spivey, 1992; Davies and Woodcock, 1996; Jacky, 1997). Case studies in these methods demonstrate many ways to use sets, bags, sequences, maps, and other data types similar to the ones in the modeling library.

AsmL (abstract state machine language) (Gurevich et al., 2005) includes high-level data structures like sets and maps and builds on the theory of partial updates (Gurevich and Tillmann, 2005) that allows pointwise changes to such data structures that may, moreover, be nested. AsmL was first supported in the model-based testing tool AsmL-T (Barnett et al., 2003) and is also supported in the Spec Explorer tool (SpecExplorer, 2006). Spec Explorer also supports an extension of the Spec# language (Barnett et al., 2005) with high-level data structures such as sets and maps.

The pruning techniques discussed in Section 11.2 are mostly based on work that was done in Spec Explorer (Veanes et al., in press). The use of composition in this context is based on Veanes et al. (2007a). The state grouping technique discussed in Section 11.2.5 is introduced in Grieskamp et al. (2002). The algorithm is also explained in Börger and Stärk (2003, Section 3.2). The technique can be extended to multiple groupings (Campbell and Veanes, 2005) that can be used to define groupings per feature in a model program with multiple features. State grouping is related to abstraction in model checking (Clarke et al., 1999).

Strategies for fully controlled systems is a special case of strategies for reactive systems. In Yannakakis (2004) such strategies are classified as *preset* strategies as opposed to *adaptive* strategies where (possibly nondeterministic) outputs of the IUT may affect the strategy. (See also Chapter 17 in this connection.) The custom strategy defined in Section 12.4.2 originates from Veanes et al. (2006).

The various notions of coverage mentioned in Section 12.4 are related to corresponding classical notions of coverage in the context of black-box testing (Beizer, 1995). Besides the use of composition, techniques discussed in Section 12.5 originate from Spec Explorer (Veanes et al., in press). The test execution algorithm described in Section 12.5.2 is a special case of the algorithm described in Chapter 16. (See also Chapter 17 in this connection.)

The book by Utting and Legeard (2006) describes several other model-based testing tools, both commercial and noncommercial.

## Part IV

## Advanced Topics
