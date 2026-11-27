
```
Program Output with Example Input Shown in Bold
What is the kitchen's length? 10 [Enter]
What is the kitchen's width? 14 [Enter]
What is the bedroom's length? 15 [Enter]
What is the bedroom's width? 12 [Enter]
What is the den's length? 20 [Enter]
What is the den's width? 30 [Enter]
The total area of the three rooms is 920
```

In lines 72, 73, and 74, the following code defines three Rectangle variables. This creates three objects, each an instance of the Rectangle class:

```
Rectangle kitchen; // To hold kitchen dimensions
Rectangle bedroom; // To hold bedroom dimensions
Rectangle den; // To hold den dimensions
```

In the example output, the user enters 10 and 14 as the length and width of the kitchen, 15 and 12 as the length and width of the bedroom, and 20 and 30 as the length and width of the den. Figure 13-9 shows the states of the objects after these values are stored in them.

### Figure 13-9

![](img/cb50af9c16179642c9b2f83307a76847_750_0.png)

Notice from Figure 13-9 that each instance of the Rectangle class has its own length and width variables. Every instance of a class has its own set of member variables that can hold their own values. The class's member functions can perform operations on specific instances of the class. For example, look at the following statement in line 79 of Program 13-2:

```
kitchen.setLength(number);
```

This statement calls the setLength member function, which stores a value in the kitchen object's length variable. Now look at the following statement in line 87:

```
bedroom.setLength(number);
```

This statement also calls the setLength member function, but this time it stores a value in the bedroom object's Length variable. Likewise, the following statement in line 95 calls the setLength member function to store a value in the den object's length variable:

```
den.setLength(number);
```

The setLength member function stores a value in a specific instance of the Rectangle class. All of the other Rectangle class member functions work in a similar way. They access one or more member variables of a specific Rectangle object.

## Avoiding Stale Data

In the Rectangle class, the getLength and getWidth member functions return the values stored in member variables, but the getArea member function returns the result of a calculation. You might be wondering why the area of the rectangle is not stored in a member variable, like the length and the width. The area is not stored in a member variable because it could potentially become stale. When the value of an item is dependent on other data and that item is not updated when the other data are changed, it is said that the item has become stale. If the area of the rectangle were stored in a member variable, the value of the member variable would become incorrect as soon as either the length or width member variables changed.

When designing a class, you should take care not to store in a member variable calculated data that could potentially become stale. Instead, provide a member function that returns the result of the calculation.

## Pointers to Objects

You can also define pointers to class objects. For example, the following statement defines a pointer variable named rectPtr:

```
Rectangle *rectPtr;
```

The rectPtr variable is not an object, but it can hold the address of a Rectangle object. The following code shows an example.

```
Rectangle myRectangle; // A Rectangle object
Rectangle *rectPtr; // A Rectangle pointer
rectPtr = &myRectangle; // rectPtr now points to myRectangle
```

The first statement creates a Rectangle object named myRectangle. The second statement creates a Rectangle pointer named rectPtr. The third statement stores the address of the myRectangle object in the rectPtr pointer. This is illustrated in Figure 13-10.

### Figure 13-10

![](img/cb50af9c16179642c9b2f83307a76847_751_0.png)

The rectPtr pointer can then be used to call member functions by using the -> operator. The following statements show examples.

```
rectPtr->setWidth(12.5);
rectPtr->setLength(4.8);
```

The first statement calls the setWidth member function, passing 12.5 as an argument. Because rectPtr points to the myRectangle object, this will cause 12.5 to be stored in the myRectangle object's width variable. The second statement calls the setLength member function, passing 4.8 as an argument. This will cause 4.8 to be stored in the myRectangle object's length variable. Figure 13-11 shows the state of the myRectangle object after these statements have executed.

### Figure 13-11

![](img/cb50af9c16179642c9b2f83307a76847_752_0.png)

Class object pointers can be used to dynamically allocate objects. The following code shows an example.

```
1 // Define a Rectangle pointer.
2 Rectangle *rectPtr;
3
4 // Dynamically allocate a Rectangle object.
5 rectPtr = new Rectangle;
6
7 // Store values in the object's width and length.
8 rectPtr->setWidth(10.0);
9 rectPtr->setLength(15.0);
10
11 // Delete the object from memory.
12 delete rectPtr;
13 rectPtr = 0;
```

Line 2 defines rectPtr as a Rectangle pointer. Line 5 uses the new operator to dynamically allocate a Rectangle object and assign its address to rectPtr. Lines 8 and 9 store values in the dynamically allocated object's width and length variables. Figure 13-12 shows the state of the dynamically allocated object after these statements have executed.

### Figure 13-12

![](img/cb50af9c16179642c9b2f83307a76847_752_1.png)

Line 12 deletes the object from memory and line 13 stores the address 0 in rectPtr. Recall from Chapter 9 that this prevents code from inadvertently using the pointer to access the area of memory that has been freed. It also prevents errors from occurring if delete is accidentally called on the pointer again.

Program 13-3 is a modification of Program 13-2. In this program, kitchen, bedroom, and den are Rectangle pointers. They are used to dynamically allocate Rectangle objects. The output is the same as Program 13-2.

### Program 13-3

```cpp
// This program creates three instances of the Rectangle class.
// #include <iostream>
using namespace std;
// Rectangle class declaration.
// Lines 6 through 62 have been left out.
63
64 /**********************************************************************
65 * Function main *
66 /**********************************************************************

68 int main()
69 {
70 double number; // To hold a number
71 double totalArea; // The total area
72 Rectangle *kitchen; // To point to kitchen dimensions
73 Rectangle *bedroom; // To point to bedroom dimensions
74 Rectangle *den; // To point to den dimensions

76 // Dynamically allocate the objects.
77 kitchen = new Rectangle;
78 bedroom = new Rectangle;
79 den = new Rectangle;

81 // Get the kitchen dimensions.
82 cout << "What is the kitchen's length? ";
83 cin >> number; // Get the length
84 kitchen->setLength(number); // Store in Kitchen object
85 cout << "What is the kitchen's width? ";
86 cin >> number; // Get the width
87 kitchen->setWidth(number); // Store in kitchen object

89 // Get the bedroom dimensions.
90 cout << "What is the bedroom's length? ";
91 cin >> number; // Get the length
92 bedroom->setLength(number); // Store in bedroom object
93 cout << "What is the bedroom's width? ";
94 cin >> number; // Get the width
95 bedroom->setWidth(number); // Store in bedroom object

97 // Get the den dimensions.
98 cout << "What is the den's length? ";
99 cin >> number; // Get the length
100 den->setLength(number); // Store in den object
101 cout << "What is the den's width? ";
102 cin >> number; // Get the width
103 den->setWidth(number); // Store in den object

105 // Calculate the total area of the three rooms.
106 totalArea = kitchen->getArea() + bedroom->getArea()
107 + den->getArea();
// Display the total area of the three rooms.
cout << "The total area of the three rooms is "
     << totalArea << endl;
// Delete the objects from memory.
delete kitchen;
delete bedroom;
delete den;
kitchen = 0; // Make kitchen point to null.
bedroom = 0; // Make bedroom point to null.
den = 0; // Make den point to null.
return 0;
}
```

## Checkpoint

myprogramminglab www.myprogramminglab.com

- 13.1 True or False: You must declare all private members of a class before the public members.

- 13.2 Assume that RetailItem is the name of a class, and the class has a void member function named setPrice which accepts a double argument. Which of the following shows the correct use of the scope resolution operator in the member function definition?
  - A) RetailItem::void setPrice(double p)
  - B) void RetailItem::setPrice(double p)

- 13.3 An object's private member variables are accessed from outside the object by
  - A) public member functions
  - B) any function
  - C) the dot operator
  - D) the scope resolution operator

- 13.4 Assume that RetailItem is the name of a class, and the class has a void member function named setPrice which accepts a double argument. If soap is an instance of the RetailItem class, which of the following statements properly uses the soap object to call the setPrice member function?
  - A) RetailItem::setPrice(1.49);
  - B) soap::setPrice(1.49);
  - C) soap.setPrice(1.49);
  - D) soap.setPrice(1.49);

- 13.5 Complete following code skeleton to declare a class named Date. The class should contain variables and functions to store and retrieve a date in the form 4/2/2012.
```
class Date
{
private:
public:
}
```
