```
234:     std::cout << "\n";
235:     listOfRobots.showAll();
236:     std::cout << "\n";
237:     listOfData.showAll();
238:     std::cout << "\n ************ \n";
239:     return 0;
240: }
```

The ParamList program asks for a series of values that will be used to set the ages of Robot objects. It then uses the same values to create Data objects. The objects are sorted by the integer value they hold in ascending order. Here's the output for a run where 9, 15, and 7 were the values entered:

```
What value (0 to stop)? 9
What value (0 to stop)? 15
What value (0 to stop)? 7
What value (0 to stop)? 0

This robot is 7 years old
This robot is 9 years old
This robot is 15 years old

7
9
15

************

Deleting Data object with value: 15
Deleting Data object with value: 9
Deleting Data object with value: 7
Deleting 15-year-old robot.
Deleting 9-year-old robot.
Deleting 7-year-old robot.
```

The program contains a lot of the same code as the Linkedlist program in Hour 19.

The biggest change is that each of the class declarations and member functions is now preceded by

```
template class <T>
```

This tells the compiler that you are parameterizing this list on a type that you will define later, when you instantiate the list. For example, the declaration of the Node class now becomes

```
template <class T>
class Node
```