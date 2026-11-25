To declare an int and a Cat instance of the parameterized list class, you would write
the following:

```
List<int> intList;
List<Cat> catList;
```

The object intList is of the type list of integers; the object catList is a list of Cat
objects. You now can use type List<int> anywhere you would normally use a
type—as the return value from a function, as a parameter to a function, and so forth.

The ParamList program (Listing 23.1) parameterizes the List object. This is an excellent
technique for building templates: Get your object working on a single type, as we
did in Hour 19. Then by parameterizing, generalize your object to handle any type.

# LISTING 23.1 The Full Text of ParamList.cpp

```
1: // Demonstrates an object-oriented approach to parameterized
2: // linked lists. The list delegates approach to parameterized
3: // The nodes. The list doesn't know the types
4: // of nodes are used, head nodes, tail nodes and internal
5: // nodes. Only the internal nodes hold Object.
6: //
7: // The Object class is created to serve as an object to
8: // hold in the linked list.
9: //
10: //
11: #include <iostream>
12:
13: enum { KisSmaller, KisLarger, KisSame};
14:
15: // Object class to put into the linked list
16: // Any class in this linked list must support two member
17: // functions: show (displays the value) and
18: // compare (returns relative position)
19: class Data
20: {
21: public:
22: Data(int newVal):value(newVal) {}
23: ~Data()
24: {
25: std::cout << "Deleting Data object with value: ";
26: std::cout << value << "\n";
27: }
28: int compare(const Data&);
29: void show() { std::cout << value << "\n"; }
30:
31: private:
32: int value;
33: };
34:
35: // compare is used to decide where in the list
36: // a particular object belongs.
37: int Data::compare(const Data& otherObject)
38: {
39: if (value < otherObject.value)
```