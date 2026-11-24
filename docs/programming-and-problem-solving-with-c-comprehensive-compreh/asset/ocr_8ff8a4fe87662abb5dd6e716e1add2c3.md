# QUICK CHECK

![](bbox=[0.465, 0.232, 0.535, 0.272])

+   1. 12.7.1 What is composition? (p. 639)
+   2. 12.7.2 Does C++ require a special language notation for composition? (p. 639)
+   3. 12.7.3 What must we use to construct an object that is declared within another class that is dependent on information provided by the constructor of that class? (p. 641)
+   4. 12.7.4 Which preprocessor directives are used to avoid multiple inclusion? (p. 642)

# 12.8 UML Diagrams

It can be difficult to understand the operation of an application just by looking at the written documentation. When many classes are interacting, keeping track of their relationships involves building a mental picture. Before long, we start drawing diagrams just to keep everything straight. Perhaps we use boxes to represent classes, and lines between them to represent collaborations (classes calling methods in other classes). Inside the boxes, we make notes about the classes. Then we start using solid and dashed lines to indicate different kinds of collaboration. Eventually, we have a diagram that captures all of the important structural information about the application. The trouble is, no one else knows what our diagram means! If programmers used a common set of symbols, then they could read one another's diagrams.

The Unified Modeling Language (UML) is just such a collection of symbols. It was developed specifically for diagramming object-oriented applications. Even though it has the word language in its name, UML is not a programming language; it is just a collection of graphical symbols. It is unified in the sense that it is made up from a combination of three different sets of symbols that were in use prior to its development. Each of those earlier conventions had its own