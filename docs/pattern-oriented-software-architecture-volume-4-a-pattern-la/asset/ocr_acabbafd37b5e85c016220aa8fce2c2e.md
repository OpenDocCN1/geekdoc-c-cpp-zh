The following diagram illustrates the use of ITERATOR in the design of the warehouse topology domain object.

![](bbox=[0.155, 0.165, 0.895, 0.515])

At first glance Visitor (447) would seem to be an alternative to ITERATOR. Like an iterator, a visitor would allow us both to separate the warehouse topology representation from traversal functionality and to support multiple concurrent traversals. However, a visitor realizes its functionality using double-dispatch. This mechanism is appropriate in cases in which traversal is paired with [domain] functionality specific to the visited storage element, such as reorganization, but overly complex for realizing simple one-by-one access to elements of the warehouse topology.