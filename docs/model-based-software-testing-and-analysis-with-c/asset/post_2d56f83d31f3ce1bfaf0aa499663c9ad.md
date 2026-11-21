
in Chapter 5, and execute it on all three implementations (the correct one and the two defective ones).

- 2. Write another model program, implementation, and stepper for the newsreader, where each action returns the value of the page state variable at the time the action exits. Write the stepper to check the return values. Make versions of this implementation with the same two defects as in Exercises 3 and 4 in Chapter 5. Generate a test suite from the model program. Execute the test suite on all three of these implementations. Are the defects revealed earlier in the execution of the test suite?

- 3. Write another model program, implementation, and stepper for the newsreader, where each action returns the value of all three state variables as C# out parameters at the time the action exits. Write the stepper to check the out parameters. Make versions of this implementation with the same two defects as in Exercises 3 and 4 in Chapter 5. Generate a test suite from the model program. Execute the test suite on all three of these implementations. Are the defects revealed earlier in the execution of the test suite?

- 4. Generate a test suite from the revised version of the reactive system model program (without unsafe states or dead states) that you wrote for Exercise 5 in Chapter 5. Execute this test suite on the implementation from Chapter 3 (with unsafe states and dead states) and on the revised implementation you wrote for Exercise 3 (without unsafe states and dead states) in Chapter 3.

- 5. Could you use ct as a unit testing tool, as an alternative to NUnit? How? What would correspond to a test and a test fixture?

## 9 Further Reading

There are many modeling languages based on guarded update rules (or something similar), including Alloy (Jackson, 2006), ASMs (Gurevich, 1995; Börger and Stärk, 2003), B (Abrial, 1996), Promela (Holzmann, 2004), TLA (Lamport, 2002), Unity (Chandy and Misra, 1988), VDM (Fitzgerald and Larsen, 1998), and Z (Woodcock and Loomes, 1989; Spivey, 1992; Davies and Woodcock, 1996; Jacky, 1997). Case studies in these languages show how different kinds of systems can be described in modeling styles similar to ours.

The immediate predecessors of the modeling library and tools described in this book are the AsmL language and the AsmL-T tool (Barnett et al., 2003), and more recently, the Spec# language and the Spec Explorer tool (Veanes et al., in press; Campbell et al., 2005a). Development on Spec Explorer continues.

Peled (2001) presents an exhaustive exploration algorithm similar to ours. Grieskamp et al. (2002) describe a more complex exploration algorithm.

Exploration has some similarities to model checking, which also generates and explores a finite state machine (FSM), but usually emphasizes verifying (or providing counterexamples to) properties expressed as formulas in temporal logic. This is similar to our checking of temporal properties, but we express them with FSMs instead of formulas. Model checking was originally described by Clarke et al. (1986) in a classic paper and later described in a survey article (Clarke et al., 1994) and a book (Clarke et al., 1999). Some other model checkers are described in the books by Peled (2001) and Holzmann (2004).

Composition of model programs is a generalization of the construction of finite automata for the intersection of regular languages. For example, see the discussion following Theorem 3.3 on pp. 59–60 of Hopcroft and Ullman (1979).

The classic books on testing are by Myers (1979), Myers et al. (2004), and Beizer (1984, 1990). Preston (1996) surveys and collects some early papers on what we now call model-based testing. Binder (1999) adds special consideration for object-oriented programs. Kaner et al. (1993) emphasize the pragmatics of testing desktop applications, including business considerations. Peled (2001) also discusses testing. All of these books have voluminous bibliographies up to their publication dates.

The review article by Lee and Yannakakis (1996) discusses generating tests from FSMs, including the postman tour. Peled (2001) also discusses the postman tour. Thimbleby (2003) presents a complete implementation of the postman tour.

## Part III

## Systems with Complex State

## 10 Modeling Systems with Structured State

In the previous chapters we saw model programs that could be exhaustively explored into their corresponding finite state machines. In this chapter, we will show how the concept of a model program can cover larger, even infinite, numbers of states and transitions.

### 10.1 “Infinite” model programs

To understand this we can introduce data types like integers and strings to our model program. Unlike the data types we have considered up to this point, numbers and strings are drawn from very large, or even infinite, domains.

```
namespace Counter1
{
    static class Contract
    {
        static int counter = 0;

        [Action]
        static void Increment() { counter = counter + 1; }

        [Action]
        static void Decrement() { counter = counter - 1; }
    }
}
```

What’s interesting here is that even with just two actions and no parameters, the number of states may grow without limit, or at least without a computationally feasible limit.

This kind of model program is _finitely branching_. In other words, there are only a finite number of transitions available in each state. As the example shows, even a finitely branching model may have a computationally infeasible number of states. We will show in Chapter 11 how to adapt our analysis techniques to cases like this. In this chapter we’ll focus on how to write model programs that benefit from the descriptive power of richer structural data types.

It is also possible to write model programs that are not finitely branching. Surprisingly, this does not necessarily mean that the number of states is unbounded. For example, here is a model program with only five states that has (computationally) infinite branching:

```
namespace Counter2
{
    static class Contract
    {
        static int counter = 0;

        [Action]
        static void ModularIncrement(int x)
        {
            counter = (counter + x) % 5;
        }
    }
}
```

This model program is infinitely branching because in every state there are an “infinite” (very large) number of integer values for the parameter x. There are only five states because the modulus operator % in this example limits the counter to five values.

The previous two examples illustrate one of the main differences between model programs and finite state machines (FSMs). FSMs always have a finite number of states and transitions, while model programs may represent systems with an unbounded number of states and transitions.

You can understand this difference by analogy. Consider the relationship between the string array type `string[]` and an enumerator of strings `IEnumerable<string>`. Conceptually, the two types are similar, but the string array is a finite type that provides a `Length` operation and random, indexed access. The enumerator, on the other hand, has a more limited interface that does not support querying for the number of elements or for random access. Instead, the enumerator allows you to get the first element in the enumeration and each successive element in turn. There is no requirement that the number of elements in the enumerator be finite.

Similarly, a data structure for an FSM provides operations that allow you to query for the number of states and transitions. A model program, in contrast, has a more limited interface. The model program allows you to get the initial state and produce transitions that take you to subsequent states. Like an enumerator, you can’t find out how many states a model program has without exploring it step by step.

Model programs with large numbers of states and transitions are not just a theoretical curiosity. Using values with large domains like strings and integers turns out to be very useful for modeling real world systems. Data types like int and string provide descriptive power. We’ll see this with an example later in this chapter. For now, let’s review the kinds of data types that can be used in writing model programs.

### 10.2 Types for model programs

You may only use certain types for state variables and action parameters in model programs that work with the tools we describe. This is necessary because exploring using these tools can only determine whether two states are equal when the state variables belong to these types.

Any of the following: .NET-provided types may be used for state variables and action parameters: bool, byte, char, double, float, int, long, short, string as well as any enum type defined by the model program.

In addition to these built-in types, you may also use the structured types and collection types described in the rest of this chapter and the object types that we will introduce later in Chapter 15.2

### 10.3 Compound values

Extending our model program with strings and integers doesn’t change the way we do state comparison. Just as in the previous chapters, two states are equal if their variables contain the same values. The string data type is compatible with this kind of equality: two strings are equal if they contain the same characters. Whether the two strings share the same location in memory doesn’t matter when asking if they are equal. This kind of equality is called structural equality. It is the kind of equality that matters for state comparison.

1 For the purposes of this chapter we use the term model program to mean a model program written in C# source, compiled into a .NET assembly and loaded as a LibraryModelProgram data type. The MOnkey package allows extenders to implement other kinds of model programs that need not rely on .NET types for internal state.

2 The modeling framework provides an interface called TabstractValue for extending the range of types permitted in model programs. This is documented in the MOnkey package. Most users will not need to do this kind of extension. Creating subclasses of CompoundValue is the easiest way to add data types.
