```
getPublisher = \[res:String] =
publisher?p = ( publisher?p |
(val (rec pp) = p
res!(pp.toString)) )

getSpace = \[res:String] =
space?s = ( space?s |
(val (rec ss) = s
res!(ss.toString)) )

getContent = \[res:String] = content?x = (content!x | res!x)
]))
```

Figure 11.7 Continued.

always holding the state's current value after the end of each operation. That is, every time that we read a state channel, we must write back to it exactly once. Since in this example, the state of an event is immutable, we could accomplish this by simply writing the state's value back to the state channel right after we read it (e.g., publisher?p = ( publisher?p | ...)).

# 11.4 Implementation in the SALSA Programming Language

In this section, we illustrate the use of the SALSA programming language in developing the same social networking example.

# 11.4.1 Agent Behavior

We write the `Agent` behavior in a separate file called `Agent.salsa` with the content as shown in figure 11.8.¹

An `agent` is defined as an actor with internal state variables, a constructor, and message handlers. Notice that we represent the dynamic set of friends, unconfirmed friends, and events as Java Vectors, which are generic and already provide standard methods to test for membership and to add and remove elements: `contains`, `add`, and `remove`, respectively. Notice also that we do not need to explicitly pass `self`, since it is a keyword in the language. We also do not need to explicitly represent continuation or response channels, but rather simply use `return` and associated return types in the message signatures (see, e.g., `toString` message handler.)