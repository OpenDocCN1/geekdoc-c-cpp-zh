represents time and the horizontal dimension represents different objects. Time flows down the page (the dimensions can be reversed, if desired).

Figure B.8 shows an example of a sequence diagram. Object boxes, together with the descending vertical lines, represent objects participating in the scenario. As always in the UML specification, the object name in each box is underlined (some objects may be identified only by a colon and a class name). Heavy borders indicate active objects.

![](bbox=[0.12, 0.28, 0.88, 0.63])

Figure B.8: Sequence diagram.

Events are represented as horizontal arrows originating from the sending object and terminating at the receiving object. Optionally, thin rectangles around instance lines can indicate focus of control. Sequence diagrams also can contain state marks to indicate explicit state changes resulting from the event exchange.

# B.4 Timing Diagrams

A timing diagram shows the explicit changes of state in one or more objects along a single time axis. Figure B.9 shows an example of a timing diagram for multiple objects