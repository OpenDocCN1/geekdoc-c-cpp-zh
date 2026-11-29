Here is the template completed for Figure 5.2:

```
Transition <t1> <(not given)>
has input places (repeat for each input place):
  <p1> <(not given)> with marking < 1 >
  <p5> <(not given)> with marking < 0 >
and has output places (repeat for each output place):
  <p3> <(not given)> with marking < 0 >
```

```
Transition <t2> <(not given)>
has input places (repeat for each input place):
  <p3> <(not given)> with marking < 0 >
and has output places (repeat for each output place):
  <p4> <(not given)> with marking < 2 >
```

```
Transition <t3> <(not given)>
has input places (repeat for each input place):
  <p5> <(not given)> with marking < 0 >
  <p2> <(not given)> with marking < 1 >
and has output places (repeat for each output place):
  <p4> <(not given)> with marking < 2 >
```

# 5.1.3.2 Database Representation

The biggest problem with Petri nets is that the graphical version does not scale up well. This is/can be mitigated by using a database with relations for the information in a Petri net, and then developing sets of useful queries. An Entity-relationship (E/R) model of such a database is given in Figure 5.4. The database possibility completely resolves the scale-up problem but the resolution is at the expense of visual clarity. Closely related to this, most users find that they use a key (or legend) to give short names to Petri net places and transitions, thereby improving communication.

![](bbox=[0.3, 0.74, 0.68, 0.83])

Figure 5.4 E/R model of a Petri net database.