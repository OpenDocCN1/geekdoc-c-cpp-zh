
![](img/7e12713effe728945bb223d2587b52e8_254_0.png)

Figure 14.14. Composition of the commands model program in Figure 14.12 with the FSM in Figure 14.13. Labels on states show the value of cmd.

![](img/7e12713effe728945bb223d2587b52e8_254_1.png)

```
FSM("Inactive", AcceptingStates ("Active"),
Transitions(t ("Inactive",ReqSetup(),"Activating"),
t ("Activating",ResSetup(____,STATUS("Cancelled")),"Inactive"),
t ("Activating",ResSetup(____,STATUS("Completed")),"Active"),
t ("Active",ReqWork(),"Active"),
t ("Active",ResWork(),"Active"))
```

Figure 14.15. Setup model program.

## 14.2.6 Composing the features

Let us now consider a composition of all of the features. We also need some scenarios to restrict the parameter domains, so that the composed model program becomes explorable. We consider two scenarios shown in Figure 14.16.

The scenario `CreditScenario` describes a client who always uses the minimum available request ID and asks for two credits when sending a request. The scenario also limits the number of requests to three. In addition, the scenario describes a “generous” server who always grants the maximum number credits to the client. Note that this scenario model program is a dependent feature of the credits model program and can therefore not be explored independently of it.

The second scenario, called `CancelScenario`, describes a client that cancels only the last request that was sent, and only if there is more than one request pending. This scenario is also a dependent feature of the sample protocol model because it references the state of the cancellation model program.

Full exploration of the sample protocol model with all the features composed with the scenarios in Figure 14.16 is shown in Figure 14.17. Notice how the features interact by synchronizing on actions whose symbols are shared. The allowed action traces of the composed model program belong to the intersection of the traces of the individual model programs.

A valid trace of actions is illustrated in Figure 14.18. In this trace all requests were completed, even though request 1 was cancelled by the client. The status field in the response actions comes from the cancellation model program, whereas the allowed message IDs comes from the credits model program. The fact that setup has to precede work is due to the setup model program. In state 2 the window of the credits model program is the set {3, 4, 5, 6} and all the map-valued state variables are empty maps. If we would remove the restriction that the server always grants the maximum number of credits, we would obtain a state transition graph that represents all the valid server behaviors for the given client behaviors. The state graph would have 24 states and 62 transitions. The final state of every valid trace would have a credits window equal to one of the sets {3}, {3, 4}, {3, 4, 5}, or {3, 4, 5, 6}, depending on the actual number credits granted by the server in the responses.

For visual validation of the behavior it is useful to restrict the size of the explored state space to a small portion of the full state space. However, if the client is being controlled by the tester and the server is observed only by the tester, it is important not to restrict the behavior of the server in order to use the composition as a test oracle. Restricting the observable behavior in the composition may lead to false negatives during testing. Testing with observable actions is the topic of Chapter 16.

```
namespace SP
{
    [Feature]
    public static class CreditScenario
    {
        static readonly Set<int> C = new Set<int>(2);
        static Set<int> M()
        {
            if (Credits.window.IsEmpty)
                return Set<int>.EmptySet;
            else
                return new Set<int>(Credits.window.Minimum());
        }

        [Action("*RegSetup(m, c)")]
        [Action("*ReqWork(m, c)")]
        static void Reg([Domain("M*")]int m, [Domain("*C")]int c) { }
        static bool RegEnabled(int m) { return m < 3; }

        [Action("*ResSetup(m, c)")]
        [Action("*ReqWork(m, c)")]
        static void Res(int m, int c) {}
        static bool ResEnabled(int m, int c)
        {
            return Credits.requests.ContainsKey(m) &&
                   Credits.requests[m] == c;
        }
    }

    [Feature]
    public static class CancelScenario
    {
        static Set<int> M()
        {
            if (Cancellation.mode.Keys.Count < 2)
                return Set<int>.EmptySet;
            else
                return new Set<int>(Cancellation.mode.Keys.Minimum());
        }

        [Action]
        static void Cancel([Domain("M*")]int m) { }
        static bool CancelEnabled(int m)
        {
            return Cancellation.mode[m] == Mode.Sent;
        }
    }
}
```

Figure 14.16. Two scenarios for the composition with the protocol features.

![](img/7e12713effe728945bb223d2587b52e8_257_0.png)

Figure 14.17. Full exploration of the sample protocol model including the scenarios in Figure 14.16.

![](img/7e12713effe728945bb223d2587b52e8_257_1.png)

Figure 14.18. A valid trace of actions in Figure 14.17.

## 14.3 Properties of model program composition

Recall from Section 7.3 that, under composition, model programs synchronize steps for shared actions and interleave actions not found in their common action vocabulary. We now describe in greater detail how actions are combined, taking into account both action symbols and arguments, including the placeholder _ (underscore). Recall that it is the actions (the terms) that are considered when combining actions, not the action methods (the C# code).

It is sometimes easier to reason about properties of composition when the action vocabularies of the composed model programs are the same. In order to do so we use a simple transformation. The effect of interleaving for nonshared actions is achieved by treating actions not in the vocabulary as self-loops. We transform a model program M with respect to a set of action symbols a1, ..., ak to a new model program called a loop extension of M for a1, ..., ak, as follows. For each action symbol a1 not in the action vocabulary of M, add a trivial guarded update rule for a1 whose enabling condition is true, and whose update rule produces no state updates, that is, every action whose symbol is a1 produces a self-loop in all states of M. In reality, this transformation is not done explicitly but is built into the product operation of model programs.

For example, consider the setup model program in Figure 14.15. The loop extension of the setup model program for Cancel, say SetupC, has the additional loop transitions:

```
t("Inactive", Cancel(), "Inactive")
t("Activating", Cancel(), "Activating")
t("Active", Cancel(), "Active")
```

The arity of an action (symbol) is the number of arguments or parameters that it takes. When describing a model program it is often convenient to omit trailing parameters of an action that are not referenced by its guarded update rule. For example, in the sample protocol model, the arity of a cancel action is one, the arity of a request action is two, and the arity of a response action is three. Given an action symbol f with arity k we often use the abbreviated form f(i1,...,ii) for some i, 0 ≤ i ≤ k, to stand for the term f(i1,...,ii, _, ..., _) with k − i trailing underscores called placeholders. For example, Cancel() stands for Cancel(_). An instance of an action with placeholders is a replacement of some (or none) of the placeholders with concrete values. A trace with placeholders is a sequence of actions with placeholders and an instance of a trace with placeholders is an instantiation of some of the placeholders in it. We often say trace to mean a trace that may contain placeholders. We say that an action or a trace is *concrete* when it has no placeholders. If a trace of a model program has placeholders, then any instance of it is a trace of that model program as well, because a placeholder indicates that the corresponding argument has no behavioral significance with respect to this model program.

1 Formally, each occurrence of a placeholder represents a fresh logic variable. A term without logic variables is called ground.

```
ReqSetup(), ResSetup(__,STATUS("Completed")), ReqWork()
```

is a trace of the setup model program, whereas

```
ReqSetup(), ResSetup(), ReqWork()
```

is not, because the following instance of it is not a trace of the setup model program.

```
ReqSetup(), ResSetup(__,STATUS("Cancelled")), ReqWork()
```

Two traces *match* if they have a common instance. Notice that two traces that have no placeholders match if and only if they are equal. For example, the trace

```
ReqSetup(1,2), ResSetup(1,_,STATUS("Completed")), ReqWork(_,3)
```

is an instance² of the trace

```
ReqSetup(1), ResSetup(__,STATUS("Completed")), ReqWork()
```

as well as the trace

```
ReqSetup(_,2), ResSetup(1), ReqWork(_,3)
```

Notice that none of the above traces are concrete.

### 14.3.1 Trace intersection

A desired property of M1 × M2 is that the set of all traces of M1 × M2 is the intersection of the set of all traces of the loop extension of M1 for A2, say M1′, and the set of traces of the loop extension of M2 for A1, say M2′. A reason why this property is important is that it makes it possible to do compositional reasoning over the traces in the following sense. If all traces of M1′ satisfy a property p and all traces of M2′ satisfy a property q, then all traces of M1 × M2 satisfy both properties p and q. A sufficient condition for the trace intersection property to be true is if M1 and M2 don't share any state variables.

Let M1 be the setup model program in Figure 14.15 and let M2 be the cancellation model program in Figure 14.7. First, let us see how the model program M1 × M2 is constructed. The state variables of M1 × M2 is the union of the state variables of M1 and M2. Let us call the state variable of M1 setMode; may take one of the three

² It is in fact the *most general common instance* of both traces; i.e., any other instance of both traces is also an instance of the most general common instance.
