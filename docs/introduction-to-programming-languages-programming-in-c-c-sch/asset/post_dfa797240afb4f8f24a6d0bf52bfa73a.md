
(187) normal block at 0x0068C3E0, 32 bytes long.
Data: <John > 4A 6F 68 6E 00 CD CD CD CD CD CD CD CD CD CD
(186) normal block at 0x0068C390, 16 bytes long.
Data: < h @ h 9 > 94 FD 1E 01 E0 C3 68 00 40 C4 68 00 39 9C DC 02
Object dump complete.
The program '[9044] MyCppProject.exe' has exited with code 0 (0x0).

After we uncomment these two delete operations, or include the destructor ~container() with delete plink operation, the memory leak problem will be fixed.

You can find more detail of Visual Studio memory leak detection tool at:

https://msdn.microsoft.com/en-us/library/x98tx3cf.aspx

Memory leak detection tools are also developed for other programming environments. For example, Valgrind is a GNU GCC/C++ memory leak detection tool. Its detail can be found at:

http://www.valgrind.org/docs/

The tool is installed in GNU GCC/C++ in ASU general server. The following commands can be used to include the memory leak detection tool:

```
g++ -o myProg -g myProg.cc // Compile
// The use of -g allows exact line numbers in error messages
valgrind --leak-check=full --tool=memcheck ./myProg
```

## 3.4 Inheritance

### 3.4.1 Class containment and inheritance

C language does not support the inheritance from one structure to another. However, we can still share the structures defined before. The way we reuse the existing structures is through a class containment mechanism, that is, we can use a structure to declare a variable within another structure, and, thus, we do not have to redefine the existing structure. Such a containment mechanism is also available in C++. For example, assume that we have defined a class Employee as follows:

```
class Employee {
char name[30];
long id;
char department[50];
int salary(int base, int bonus) { ... };
int tax(int thisMonth, int thisYear) { ... };
}
```

Now we want to define a linked list to hold the information of all the employees. We can then define an employee node class in the following two different ways:

```
// Definition 1:
class EmployeeNode {
Employee data; // containing the class Employee
EmployeeNode *next;
}
```

```
// Definition 2:
class EmployeeNode2 {
   char   name[30];
   long   id;
   char   department[50];
   int    salary(int base, int bonus) { ... };
   int    tax(int thisMonth, int thisYear) { ... };
   EmployeeNode *next;
}
```

In the definition of EmployeeNode1, we contain an Employee class in the EmployeeNode1 class, while in the definition of EmployeeNode2, we copy (rewrite) all the data members and member functions into the new class. What are the advantages and disadvantages of these two definitions?

The advantages of using a containment mechanism are:

- The new class is more concise;
- There is a level of abstraction in the EmployeeNode1. This class has only two members: A data member that contains employee information and a pointer that points to the next node. Normally, we do not need the detail of the data. However, if we do need to access the detail of the data member, it will be a bit less convenient. For example, if we declare a stack object by “EmployeeNode x;”, then we will have to use x.data.name (three sections), x.data.id, x.data.department, x.data.salary(), and x.data.tax() to access the members, and use x.next (two sections only) to access the next member in EmployeeNode1 object. Since the members from the Employee class are not semantically related to the next member in the EmployeeNode1, it makes sense to separate them in two different levels.

The second advantage could become a disadvantage if these members are semantically related and should not be separated. Now we define two new manager classes based on the employee class as follows:

```
// Definition 1:
class Manager1 {
   Employee empl;   // containing the class Employee
   int    rank;
}
```

```
// Definition 2:
class Manager2 {
   char   name[30];
   long   id;
   char   department[50];
   int    salary(int base, int bonus) { ... };
   int    tax(int thisMonth, int thisYear) { ... };
   int    rank;
}
```

Here the extra member rank defined in the manager classes is related to the members in the Employee class. It should be put at the same level as the other members, so that members’ name, id, department, salary(), and tax() can be accessed in the same way as the member rank. Thus, the class definition Manager2 is more suitable than Manager1.

What is wrong with the definition of the Manager2 class? There are several problems associated with the approach of repeating the members in another class:

- It wastes time and space, especially when the member functions `salary()` and `tax()` in the `Employee` class are very long.
- A more serious problem is data integrity: Redundant structures exist in your program. When you change the `Employee` class, you must change the `Manager2` class to preserve data integrity. If you have multiple redundant data in different places, it is very difficult to maintain the code.

Object-oriented programming languages introduced the inheritance mechanism to address the problem. The **inheritance mechanism** supports the definition of a new class based on an existing class. In C++, the existing class is called the **base class** and the new class is called the **derived class**. In Java, they are called parent (super) class and child (sub) class, respectively. The inheritance mechanism allows the derived class to

- inherit all members (data members and member functions) of the base class without having to repeat any of them;
- be able to add new members;
- be able to redefine members of the base class.

Using the inheritance mechanism, we can define a new manager class as follows:

```
class Manager3 : public Employee {
    int rank;
}
```

The `Manager3` class can be used in exactly the same way as the `Manager2` class; that is, we can access the inherited members from the `Employee` class in the same way as using the new member `rank`. The only difference is that when the members of the `Employee` class are modified, the inherited members of the `Manager3` class are automatically modified.

As we can see from the above discussion, containment and inheritance mechanisms have different applications. Now the question is how can we decide what mechanism is the right one for a particular situation? As mentioned above, we can make the decision based on whether the new members are really related to the members in the base class. Another way to help you make the decision is to characterize the containment relation and the inheritance relation as **“has-a”** relation and **“is-a”** relation. For example, an employee node (in a linked list) has an employee as its data, a car has-a wheel, a university has-a student; and a manager is-an employee, pixel is-a point, etc. Whenever the has-a relation holds, we apply the containment mechanism, and whenever the is-a relation holds, we apply the inheritance mechanism. For example:

- Since it is better to consider that the employee node `has-an` (contains an) employee than to consider that the employee node `is-an` employee, we should apply the containment mechanism.
- Since it is better to consider that the manager `is-an` employee than to consider that the manager `has-an` (contains an) employee, we should apply the inheritance mechanism.

Now we examine our `Queue` and `PriQueue` example at the beginning of the chapter. Obviously, it is better to consider that the priority queue `PriQueue` `is-a` `Queue` than to consider that the `PriQueue` `has-a` `Queue`. Thus, we used the inheritance mechanism to define the `PriQueue`.

```cpp
class PriQueue : public Queue {
public:
int getMax(void); // return and remove the max value from the queue
PriQueue(int n) : Queue(n) { };
// base class constructor may not be inherited. It has to be explicitly
// called. PriQueue's constructor simply calls Queue's constructor;
~PriQueue() { // base class destructor may not be called here or
delete buffer; // inherited. We must explicitly use delete.
buffer = 0;
};
};
```

The third line defines a new member in the PriQueue class that returns and removes the element with the maximum value from the queue. The fourth line defines the constructor of the PriQueue class. Please note that the base class's constructor may not be inherited. It has to be explicitly called. PriQueue's constructor simply calls the Queue's constructor. The next member function is the destructor of the PriQueue class. The base class's destructor may not be inherited and may not be called in the derived class's destructor. Thus, we have to use the explicit delete operation to delete the objects created in the constructor of the PriQueue class.

Inheritance is useful in associating many related classes and organizing them into a hierarchy of classes. From this section and in the following sections, we will use a more complicated example to illustrate the major properties of object-oriented programming languages, including inheritance, class hierarchy, virtual function, late binding, polymorphism, and type checking.

### 3.4.2 Inheritance and virtual function

In using inheritance, if a member only shares the name with its base class and has a different data structure or functionality, we can redefine or override the member in the derived class. For any member of a class to be redefined, we must put the keyword virtual before the name. In the derived classes, we may, but we do not have to, use the keyword virtual before the member that has been declared as virtual. If a member is declared as virtual, all redefined members in the derived classes will be virtual, no matter whether the keyword virtual is used or not. The destructor of a class must be defined as virtual if the class is used as a base class and there are destructors defined in the derived classes.

The following program defines four classes: Color, Shape, Rectangle, and Triangle. The Shape is the base class and the Rectangle and Triangle are its child class. The Color does not have an inheritance relationship with the other classes. It is used as a member in the Shape class. The program demonstrates the use of inheritance and virtual functions.

```cpp
#include <iostream>
#include <stdlib.h>
#include <stdio.h>
#include <string>
using namespace std;
#pragma warning(disable: 4996) // comment out if not in Visual Studio
class Color {
public:
string name;
```
