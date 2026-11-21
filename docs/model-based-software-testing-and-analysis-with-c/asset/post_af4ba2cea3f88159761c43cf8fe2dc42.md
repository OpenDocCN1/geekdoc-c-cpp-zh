
using System;
using NModel.Conformance;
using NModel.Terms;

namespace BagImplTestHarness
{
    public class Stepper : IStepper
    {
        BagImpl bag = new BagImpl.BagImpl();

        public Action DoAction(Action a)
        {
            switch (a.Name)
            {
                case "*Add":
                    bag.Add((string)a[0]);
                    return null;
                case "*Delete":
                    bag.Delete((string)a[0]);
                    return null;
                case "*Lookup_Start":
                    int c = bag.Lookup((string)a[0]);
                    return Action.Create("Lookup_Finish", c);
                case "*Count_Start":
                    return Action.Create("Count_Finish", bag.Count);
                default:
                    throw new Exception("Unexpected action " + a);
            }
        }

        public void Reset()
        {
            bag = new BagImpl();
        }
    }
}
```

Figure 12.4. Bag stepper.

using System;
using System.Collections.Generic;
using NModel.Terms;
using NModel.Execution;
using NModel;

namespace NModel.Conformance
{
    public interface IStrategy
    {
        Set<Symbol> ActionSymbols { get; }
        IState CurrentState { get; }
        bool IsInAcceptingState { get; }
        void Reset();
        bool IsActionEnabled(Action action, out string reason);
        Action SelectAction(Set<Symbol> actionSymbols);
        void DoAction(Action action);
    }
}
```

Figure 12.5. The IStrategy interface.

a tester state. For example, the tester may have a counter of how many individual test steps (transitions) have been made in total to be able to distinguish between different occurrences of the same model state. In the offline case the value of the counter is enough for the tester to know what action to select or to expect next, namely if the counter is n then the next action is the nth action in the test suite (assuming the test suite contains a single sequence of actions).

With on-the-fly testing, the selection of actions is dynamic and happens during testing: there is no precomputed test suite and the full state machine does not need to be known in advance. The tester state needs to be rich enough to record information needed to select the next action. In particular, the tester state must have a reference to the current model state in order to know what actions are enabled. An action that is not enabled in the model must not be selected by the tester, because conformance to the model would be violated.

A way to realize a particular on-the-fly tester is to implement a custom strategy. The ct tool can be provided with a custom strategy using the strategy option. A strategy is implemented by providing the IStrategy interface shown in Figure 12.5 that is assumed to provide the following functionality:

- The ActionSymbols property gets the set of all possible action symbols in the model.
- The CurrentState property gets the current model state.
- The IsInAcceptingState property returns true if the current model state is an accepting state. A test run is allowed to finish only in an accepting state.
- The Reset action restores the model to its initial state. After resetting CurrentState is the initial state of the model. This does not mean that the full tester state is restored to the initial state. Typically, the strategy keeps history of prior test runs that affects what action is selected next.
- The IsActionEnabled method returns true if the given action is enabled in the current model state. It returns false otherwise, and outputs a reason why the action is not enabled.
- The SelectAction method returns an action that is enabled in the current model state and whose action symbol is in the given set of action symbols. The given set of action symbols may be a proper subset of ActionSymbols. The method returns null if no action can be selected.
- The DoAction method executes the given action in the model so that CurrentState gets the target state of this transition. A precondition of this method is that the given action is enabled in the current state. If the action is not enabled, the behavior of the model program is unpredictable.

The strategy is constructed for a given model program and holds a reference to it. The strategy stores the current state of the model and it knows, by using the model program, which actions are currently enabled, that is, which actions are enabled in the current state. The strategy can use additional state to record history, for example, previously taken actions, in order to implement a particular algorithm for selecting the next action to be executed.

### 12.3.1 Default strategy

A default or basic strategy for a given model program is provided by the Strategy class. The basic strategy has no additional tester state, it implements a so-called memoryless action selection strategy; a call to SelectAction computes, in the current state, the set of all enabled actions with the given action symbols and returns a randomly chosen action from among those, or null if the set is empty.

We can use the conformance tester ctr to run the restricted bag model program against the bag stepper. As it happens, the very first test fails with a trace consisting of a single action Lookup.Start(null) with a failure reason that null cannot be a key in the dictionary that is used to implement the bag. We can fix that bug easily by counting null values separately and not trying to insert null or to look it up in the dictionary. For now let us assume that the set of parameters is restricted to "" and "b"; that is, we change the definition of Σ in Figure 12.3 to

```
readonly static Set<string> B = new Set<string>("", "b");
```

After a couple of executions of ct we get another failure trace:

```
TestResult(2, Verdict("Failure"),
"Action 'Count_Finish(1)' not enabled in the model
Unexpected return value of finish action, expected: Count_Finish(2)
Unexpected finish action.",
Trace(
Count_Start(),
Count_Finish(0),
Delete(""),
Add(""),
Add("b"),
Add(""),
Delete(""),
Delete("b"),
Count_Start(),
Count_Finish(1)
)
)
```

Here the error is that the last call to Count returns 1 instead of 2. Note that there must be two empty strings in the table at this point. By inspecting the implementation we can see that when an element is deleted, a case is missing for the situation when the count of the element that is deleted becomes 0. If this happens then the deletion should also remove the element from the table. It is left as an exercise to the reader to correct the two errors in the implementation and rerun ct.

### 12.4 Coverage-directed strategies

Coverage is a measure of how much testing has been done. Testing achieves better coverage by exercising the implementation more thoroughly. A custom strategy can be designed to achieve good coverage according to a measure chosen by the designer. The basic strategy provides random walks of a given number of steps, restarting from the initial state each time. Purely random selection of actions may be wasteful, and often one can do better. The basic idea is to keep a history of previously taken steps. Here we look at how to implement a customized strategy for a given model program that keeps track of a set of abstract coverage points. The algorithm that we are presenting here should be seen as an example of how to implement your own testing strategies, using the IStrategy and the ModelProgram interfaces as extension points of the modeling library.

### 12.4.1 Coverage points

There are many ways to measure coverage. Coverage points provide a uniform way to handle different coverage measures. A coverage point is a part or property of a program used to measure coverage, by counting how many times it is executed, visited, or otherwise exercised. A state, an action, or a branch in the code could be a coverage point.

Let us consider a fixed explorable model program. Suppose that given a state s and an action a, one can calculate a collection of coverage points that are visited (covered) in the model program if a is executed from state s. In general, the same coverage point can be visited multiple times but the order in which the coverage points are visited is irrelevant; thus, the collection is intuitively a bag. A coverage point is represented by a term. The type of a function that, given a state and an action, computes a bag of coverage points is called a CoverageFunction and is defined in the NModel.Conformance namespace as follows.¹

```
delegate Bag<Term> CoverageFunction(IState s, Action a);
```

Coverage points can reflect structural coverage as well as behavioral coverage of the model program. Here are some concrete examples of some common notions of coverage. The first two are examples of structural coverage of the model program, whereas the remaining three are examples of behavioral coverage because they are independent of the structure of the model program.

### Vocabulary coverage

The simplest example of a coverage function is one that returns a bag containing just the action symbol. In other words, it is ignored from which state the action is explored and what arguments the action takes.

```
Bag<Term> GetVocabularyCoverage(IState s, Action a) { return new Bag<Term>(a.FunctionSymbol.AsTerm); }
```

### Annotation coverage

Suppose you want to cover different cases or code branches inside one action method. You can annotate the model program with explicit coverage points using the Execute.AddCoveragePoint method in order to record what case has been taken. The following example shows how to annotate the bag model in Figure 12.2 with two coverage points that distinguish between the two cases when an element that is to be deleted occurs in the bag or does not occur in the bag.

```
[Action]
static void Delete(string element)
{
