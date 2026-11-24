facility has already been seen with the built-in names True and False which are the only values for the bool type. In fact, they are instances of nullary constructors; that is, constructors which have no parameters. By contrast, constructors which take a single or tuple argument are known as unary constructors. Similarly, Miranda allows constructors to have a higher arity with two or more curried arguments.

# Enumerated algebraic type definition

The following example introduces an algebraic type representing the possible states of a set of traffic lights. In the UK a set of traffic lights has three colours (red, amber and green) and cycles between four states; the two primary states green (go) and red (stop), plus two intermediate states amber and (red + amber).4 The sequence of states is green, amber, red, (red + amber).

```
traffic_light ::= Green | Amber |
Red | Red_amber
```

Green, Amber, Red and Red_amber are actually constructors for traffic_light; though in this new sort of construction the constructors construct nothing but themselves!

# Enumerated algebraic type usage

The following session shows that enumerated algebraic types may be used in the same manner as any other type:

```
next_state :: traffic_light -> traffic_light
next_state Green = Amber
next_state Amber = Red
next_state Red = Red_amber
next_state Red_amber = Green
```

```
Miranda map next_state [Green, Amber, Red, Red_amber]
[Amber,Red,Red_amber,Green]
```

It must also be noted that pattern matching on enumerated algebraic types follows the same rules as for all other types, in that every possible enumeration should be matched. For example, the following definition of traffic_light does not match the constructor Red:

4 The combination of two colours for one of the intermediate states makes it possible to predict the next state in the sequence without the expense of adding a fourth coloured light. Although four states could be represented by only two coloured lights, there would be an ambiguity between one of the states and a power failure!