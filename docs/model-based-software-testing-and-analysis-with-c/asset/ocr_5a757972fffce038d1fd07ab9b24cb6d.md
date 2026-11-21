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

# 12.5.4 More on strategies

Implementing a particular strategy is the most flexible way of creating a customized on-the-fly testing algorithm.

Sampling. The technique that was illustrated in Section 12.4 uses a particular sampling algorithm. There are many different ways to implement similar algorithms that may, for example, keep more tester state and use other criteria besides rewards to select actions. One may, for example, assign penalties to certain actions or action paths in order to avoid failures that have already been discovered. This is useful if on-the-fly testing is used as a stress testing tool that can run millions of test runs. In that case it is desirable not to run into the same error over and over again.

Using action weights to match operational profiles. Another technique that can be implemented with a custom strategy is the use of decrementing action weights. The idea is the following. Let us for simplicity assume that all actions are without parameters, the idea can be generalized for actions with parameters, or it can be applied to action symbols only by ignoring the parameters. Imagine that there is a