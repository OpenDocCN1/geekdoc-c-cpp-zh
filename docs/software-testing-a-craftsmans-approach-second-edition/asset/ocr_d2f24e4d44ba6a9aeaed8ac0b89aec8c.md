![](bbox=[0.31, 0.07, 0.73, 0.26])

Figure 18.7 Message connections between objects.

the define/use paths (du-path) in a way very similar to that for procedural code. Even though four types of nodes exist, we still have paths among them; so we simply ignore the types of nodes in a du-path and focus only on the connectivity.

# 18.3.2 Inheritance-Induced Data Flow

Consider an inheritance tree in which the value of a data item is defined; and in that tree, consider a chain that begins with a data place where the value is defined. and ends at the “bottom” of the tree. That chain will be an alternating sequence of data places and degenerate method execution paths, in which the method execution paths implement the inheritance mechanism of the object-oriented language. This framework therefore supports several forms of inheritance: single, multiple, and selective multiple. The EMDPN that expresses inheritance is comprised only of data places and method execution paths, as shown in Figure 18.8.

![](bbox=[0.44, 0.61, 0.57, 0.87])

Figure 18.8 Data flow with inheritance.