```
prior_state :: traffic_light -> traffic_light
prior_state Green = Red_amber
prior_state Amber = Green
prior_state Red_amber = Red
```

This will compile successfully but generate a run-time error if applied to Red:

```
program error: missing case in definition of prior_state
```

# Exercise 6.2

Given the algebraic type

```
action ::= Stop | No_change | Start
| Slow_down | Prepare_to_start
```

write a function to take the appropriate action at each possible change in state for traffic_light.

# Exercise 6.3

A Bochvar three-state logic has constants to indicate whether an expression is true, false or meaningless. Provide an algebraic type definition for this logic together with functions to perform the equivalent three-state versions of &, \/ and logical implication. Note that if any part of an expression is meaningless then the entire expression should be considered meaningless.

# Grep revisited

Enumeration can be used to improve the grep program by representing the "ONCE" and "ZERO_MORE" match types as follows:

```
mtype ::= ZERO_MORE | ONCE
```

This is a more elegant solution than using strings to represent the match types. It is also safer and guarantees consistency across functions because Miranda will only allow pattern matching with the two constructors. Otherwise, using the approach shown in Chapter 3, it would be possible accidentally to enter a meaningless string, such as "ZERO_MORE" (where the digit 0 is mistakenly used instead of the character 0) in one of the function patterns for startswith. This is a legal string—but it will never be matched. Enumeration ensures that only legal options are considered.

# 6.3 Constructors and functions

This section summarizes how constructors differ from functions in their use in function patterns and how they are similar for other purposes. Finally, there is