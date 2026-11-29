Convention 2: Places may be inputs to more than one transition; symmetrically, places may be outputs of more than one transition.

Convention 3: Events are either inputs to transitions, or outputs of transitions; not both.

Convention 4: Transitions must have at least one input (event or place) and at least one output (again, event or place).

# 6.1.3 Nongraphical Representations

As we saw for ordinary Petri nets, EDPNs can have either textual or database representations. Both forms are useful, and both relieve the scale-up problem of EDPN drawings, at the expense of loss of visual flow information.

# 6.1.3.1 Textual Representation

The textual template we had in Chapter 5 for ordinary Petri nets requires only a slight modification to be used for EDPNs.

```
Transition <transition Id> <transition name>
has input places (repeat for each input place):
<place 1> <place name> with marking <number of tokens>
and has output places (repeat for each output place):
<place 1> <place name> with marking <number of tokens>
has input events (repeat for each input event):
<event 1> <event name> with marking <number of tokens>
and has output events (repeat for each output event):
<event 1> <event name> with marking <number of tokens>
```

Here is the completed EDPN template for transition s1 in Figure 6.2.

```
Transition <s1> <transition INT to LOW>
has input places (repeat for each input place):
<d1> <lever at INT > with marking <1 token>
and has output places (repeat for each output place):
<d2> <lever at LOW> with marking <0 tokens>
has input events (repeat for each input event):
<p1> <move lever up one position> with marking <0 tokens>
and has output events (repeat for each output event):
<p3> <deliver 30 wipes per minute> with marking <0 tokens>
```

# 6.1.3.2 Database Representation

The E/R model in Figure 6.3 contains all the relations needed to fully describe an EDPN. All relations are many-to-many with optional participation, that is, their UML min/max descriptions are all (0..n).