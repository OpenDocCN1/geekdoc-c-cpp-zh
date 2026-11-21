
![](img/7e12713effe728945bb223d2587b52e8_137_0.png)

Figure 7.4. Client/server: server feature included, client feature not included.

all of its action methods are true (in all the included features and other classes). During exploration, the combined action is executed repeatedly in each state, with each combination of parameter values that is enabled in all of the features. When the combined action executes, all of the action methods for that action execute, as if in parallel (actually, in some order that cannot be predicted). This only makes sense if in the next state after executing all the action methods is the same for any order of execution. This is assured if none of the action methods assigns state variables that are used by other action methods in the same action.

Here we show how to combine features to control parameter generation, an aspect of scenario control. Recall that each parameter of each action method must be provided with a domain, a set of argument values for that parameter. In each state, exploration executes each action method repeatedly, using as many different values as it can from the domains of all its parameters, so larger domains result in more transitions and more runs. Therefore, selecting domains can limit or select runs. In our examples in Chapter 5, each domain is coded directly into the contract model program. In the client/server example, one particular domain Temperatures is always used for the datum parameter of the ServerSend action method:

```
[Action]
static void ServerSend([Domain("Temperatures")] double datum)
...
static Set<double> Temperatures()
...
```

This code is inflexible. It is often better to separate the domains from the contract model program, so the same model program can be configured with different domains for different scenarios. Figure 7.5 shows how to use features to achieve this. In the contract model program, code the action method without a domain. Then, in a feature, code an action method with the same name, but include the domain. Leave the body of this action method empty. To select that domain, include that feature. When the combined action executes, the domain from the selected feature is used, and the body of the action method in the contract model program executes with a parameter value from that domain. (In this example the feature has no enabling conditions; the ones in the contract model program are sufficient.) Create different features that use different domains and include the one that generates the scenario you want. You must include one of these features; a model program cannot be explored (is not explorable) if there are parameters without domains.

## 7.3 Composition

Composition combines separate model programs into a new model program called the product. The product formed by composing model programs M1 and M2 is written M1 × M2 or M1||M2. Composition is performed automatically by the analysis and testing tools when multiple model programs are named on the command line; the tools can then analyze or test from the product. You can also do composition in programs you write by calling the library. Composition can be used to build up complex model programs by combining simpler ones (as we shall see in Chapter 14). In this chapter we use it for scenario control.

The next section explains how composition is done. The section after that describes some additional styles for coding model programs that make it easy to write scenarios for composition. In Section 7.3.3 we will return to using composition for scenario control.

### 7.3.1 Understanding composition

Recall that features are classes in the same model program (the same namespace), which may use the same state variables and are compiled into the same assembly. In contrast, we compose separate model programs, which can be in separate namespaces and can be compiled into separate assemblies. All of the tools accept any number of model programs; they form the product of all of them. No special coding is needed to prepare model programs for composition (no attributes, etc.). Any two (or more) model programs can be composed (although the product is not always useful, of course). The product of two or more model programs has all the state variables and all the actions of each of the composed programs. The key idea in composition is that

```
namespace ClientServer
{
    ...
    static class ClientServer
    {
        // State variables, methods used by all features
        ..
        [Action]
        static void ServerSend(double datum) // No [Domain], use features instead
        ...
    }

    [Feature]
    static class TemperatureX2
    {
        readonly static Set<double> Temperatures = new Set<double>(99.9, 100.0);

        [Action]
        static void ServerSend([Domain("Temperatures")] double datum) {}
    }

    [Feature]
    static class TemperatureX4
    {
        readonly static Set<double> Temperatures =
            new Set<double>(98.8, 99.9, 100.0, 101.1);

        [Action]
        static void ServerSend([Domain("Temperatures")] double datum) {}
    }

    // Factory class, factory methods select features with different domains
    public static class Factory
    {
        public static ModelProgram CreateWithTemperatureX2()
        {
            return new LibraryModelProgram(typeof(Factory).Assembly,
                "ClientServer",
                new Set<string>("TemperatureX2"));
        }

        public static ModelProgram CreateWithTemperatureX4()
        {
            ...
        }
    }
}
```

Figure 7.5. Client/server: model program with features that select domains (excerpts).

![](img/7e12713effe728945bb223d2587b52e8_140_0.png)

Figure 7.6. Model program M1.

*shared actions* that have the same name in two or more of the composed programs are one action in the product. They execute together, and can only execute when all of the actions are simultaneously enabled in each of their programs.

The requirement in composition that shared actions must be enabled simultaneously in every composed program where they occur often has the effect of restricting behavior, eliminating some runs. That is why composition is useful for scenario control. Composition restricts behavior to the intersection of the runs of each composed program. In other words, the runs of the product are the runs that are allowed by every one of the composed programs.¹

However, there is an important exception: Actions that are not shared can interleave in any order in the product, and can execute whenever they are enabled in their own programs. If you wish to suppress this interleaving, you must add those actions to the other model programs (so there are no longer any unshared actions), and disable those actions in every state in the other model programs.

To summarize: Under composition, model programs synchronize steps for shared actions and interleave actions not found in their common action vocabulary.

Here is a small example. M1 and M2 are model programs; for this discussion it is most helpful to show the FSM of each program. M1 has actions A() and B(2) that make transitions from the initial state 0 to state 1 to the accepting state 2 (Figure 7.6). M2 has actions B() and C() that make transitions from state 0 to 1 and back again; here state 0 is both the initial state and the accepting state (Figure 7.7). Their product M1 × M2 appears in Figure 7.8. All three actions appear in the product.

¹ Composition of model programs is a generalization of the construction of finite automata for the intersection of regular languages. For example, see the discussion following Theorem 3.3 on pp. 59-60 of Hopcroft and Ullman (1979).

![](img/7e12713effe728945bb223d2587b52e8_141_0.png)

Figure 7.7. Model program M2.

![](img/7e12713effe728945bb223d2587b52e8_141_1.png)

Figure 7.8. Model program M1 × M2, the product of M1 and M2.

Let us explain exactly how the FSM of the product M1 × M2 in Figure 7.8 was obtained. There is a systematic method for generating the product of two model programs. First, identify the action vocabulary for each program, and the unshared actions from the other program. For M1 the action vocabulary is a, b, and there is one unshared action, c; for M2 the action vocabulary is b, c and the unshared action is a. Then, form the loop extension of each program: at each state, add a self-loop transition for each of the unshared actions. The two loop extensions now have the same action vocabulary. Moreover, in the loop extensions, actions with the same action symbol are made to have the same arity (number of parameters) by extending them with placeholder parameters indicated by _ (underscore). Here the action b() from M2 becomes b(_) in the loop extension of M2, so it has the same arity as B(2) in M1. Figures 7.9 and 7.10 show the loop extensions of M1 and M2, respectively. The product is generated from these loop extensions.
