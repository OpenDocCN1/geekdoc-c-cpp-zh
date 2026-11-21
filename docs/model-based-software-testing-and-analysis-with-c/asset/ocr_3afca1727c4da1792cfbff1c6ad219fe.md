states 0 and 2 have been explored.) The algorithm terminates when the frontier is empty.

If the model program is finite, this algorithm always terminates. When it does, the collection of transitions is the true FSM. Variations are possible. In Figure 6.7 the frontier is a sequence and new states are appended to the tail. This results in breadth-first exploration of the graph of the FSM. If new states were pushed on the head, depth-first exploration would occur instead. When exploration is exhaustive, as it is here, the final result is the same; otherwise, the two strategies explore different subsets of the true FSM.

Interactive exploration works almost the same way. Instead of working through the frontier sequentially until it is empty, interactive exploration allows the user to choose elements from the frontier in any order, and to exit at any time. Where exhaustive exploration has this:

```
```
while (!frontier.IsEmpty)
{
    State current = frontier.Head; // choose first element of frontier
    frontier = frontier.Tail; // all but first element of frontier
    ...
}
```
```

Interactive exploration has something like this:

```
```
while (!frontier.IsEmpty && still_interested)
{
    State current = frontier.Choose(i); // choose an element of frontier
    frontier = frontier.Remove(current); // remove that element
    ...
}
```
```

This same algorithm can be easily extended to explore infinite model programs, because it is lazy: it delays computing each next state until it is needed, growing the FSM on the frontier as it goes, always adding to an incomplete subset of the true FSM. To limit exploration it is only necessary to add a stopping rule to exit before the frontier is empty. In fact, the mpv tool already provides one stopping rule: exploration stops after a certain number of transitions, MaxTransitions, has been found. It could be coded this way:

```
```
while (!frontier.IsEmpty && transitions.Count < MaxTransitions)
    ...
```
```

In mpv, MaxTransitions can be set on the command line, in a configuration file, or in the graphical user interface.

In this simplified description we have not discussed parameter generation, which assigns values to the parameters of action methods. Recall that parameter values are