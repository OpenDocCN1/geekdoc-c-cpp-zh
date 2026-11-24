![](bbox=[0.28, 0.12, 0.58, 0.22])

![](bbox=[0.6, 0.1, 0.9, 0.23])

![](bbox=[0.38, 0.24, 0.62, 0.37])

# **Figure 2.10** Minimization of the DFA of Figure 2.9. In each step we split a set of states to eliminate a transition ambiguity.

most automatically generated automata use tables. Tables are hard to create by hand, but easier than code to create from within a program. Likewise, nested case statements are easier to write and to debug than the ad hoc approach of Figure 2.5, if not quite as efficient. Unix's 1ex/1ex1ex tool produces C language output containing tables and a customized driver.

# **EXAMPLE 2.16** Nested case statement automaton

```
```
state := 1    -- start state
loop
    read cur_char
    case state of
        1: case cur_char of
            'A'..'Z','a'..'z' .....
            '0'..'9' .....
            ' ' .....
            ...
        2: case cur_char of
            ...
        ...
        n: case cur_char of
            ...
```
```

The outer case statement covers the states of the finite automaton. The inner case statements cover the transitions out of each state. Most of the inner clauses simply set a new state. Some return from the scanner with the current token. (If