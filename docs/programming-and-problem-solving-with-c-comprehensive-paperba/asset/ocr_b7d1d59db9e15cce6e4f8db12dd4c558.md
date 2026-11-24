QUICK CHECK
13.5.1 What value is used to keep a list of objects sorted? (p. 695)
13.5.2 What value can we use to keep a sorted list of Entry objects? (p. 695)

# 13.6 More on UML Diagrams

In Chapter 12, we introduced UML diagrams that show how classes relate to one another. It is clear that the sorted list of Entry objects is quite complex. Let's examine how the classes relate to one another.

Class Entry contains (through composition) objects of classes Name and TimeOfDay.

![](bbox=[0.18, 0.34, 0.42, 0.55])

In turn, class SortedList contains an array of Entry objects.

![](bbox=[0.07, 0.63, 0.2, 0.84])

Now add the client program into the mix. What is its relationship to these classes? In our example, main declares three variables of type Entry and then inserts them into a variable of type SortedList. Through these our client program also contains objects of classes Name and TimeOfDay.