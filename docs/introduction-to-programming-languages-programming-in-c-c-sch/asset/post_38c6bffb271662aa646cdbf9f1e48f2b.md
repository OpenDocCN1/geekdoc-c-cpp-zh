
```
front = 0;
return true;
}
```

```
int PriQueue::getMax(void) { // get & remove max value from priority queue
int i, max, imax;
if (front < rear) {
    max = buffer[front];
    imax = front; // imax holds the index of current max value
    for (i=front;i<rear;i++) {
        if (max < buffer[i]) {
            max = buffer[i];
            imax = i;
        }
    }
    for (i=imax;i<rear-1;i++)
        buffer[i]=buffer[i+1]; // remove the max value
    rear = rear - 1;
    return max;
}
else {
    cout<< "Error: Queue empty"<<endl;
    return -1;
}
}
```

```
void main() {
    // main function must be outside any class
    Queue Q1(5); // will call constructor Queue(int)
    Q1.enqueue(2); // insert 2 into Q1
    Q1.enqueue(8); // insert 8 into Q1
    int x = Q1.dequeue();
    int y = Q1.dequeue();
    cout << "x = " << x << " y = " << y << endl;
    Queue *Q2 = new Queue(4); // will call constructor Queue(int)
    Q2->enqueue(12); // insert 12 into Q2
    Q2->enqueue(18); // insert 18 into Q2
    x = Q2->dequeue();
    y = Q2->dequeue();
    cout << "x = " << x << " y = " << y << endl;
    PriQueue *Q3 = new PriQueue(4); // will call constructor Queue(int)
    Q3->enqueue(12); // insert 12 into Q3
    Q3->enqueue(18); // insert 18 into Q3
    Q3->enqueue(14); // insert 14 into Q3
    x = Q3->getMax();
    y = Q3->getMax();
    cout << "x = " << x << endl << "y = " << y << endl;
    delete Q2; Q2 = NULL;
    delete Q3; Q3 = NULL;
}
```

## 3.2 Class definition and composition

The class is the fundamental building block of C++ programs. A class consists of a number of class members. A member can be a data member or a function member (also called a member function or method).

### 3.2.1 Class definition

The syntax of the class definition is given in Figure 3.1. The access privilege of a member has three levels. If a member is prefixed with the public access privilege, the member can be accessed by any functions inside or outside the class. If a member is prefixed with no access privilege (default access privilege) or the private access privilege, the member can only be accessed by member functions within the same class. If a member is prefixed with the protected access privilege, the member can only be accessed by member functions within the same class and the inherited classes (derived classes).

![](img/2d62ff58ee858b9744f03ead2bbceaf2_164_0.png)

Figure 3.1. Syntax graphs of class definition.

Public and protected access privileges give access to the group of classes that meet the conditions. C++ also allows a class to give access to any particular class or function through the definition of friend access. For example, when you define class A, you can list class B and function C as friends. Then, all functions in class B and function C will be able to access all public, protected, and private data and functions in A. In other words, a friend function has the same access privilege as a function inside the class. Notice that the friendship is not mutual. If class A lists class B as a friend, all functions in class B can access all members in class A. However, the functions in class B cannot access the protected and private members. The following code shows an example of declaring a friend class.

```
#include <iostream>
using namespace std;
class Circle {
friend class Cylinder; // Declare class Cylinder as a friend
private:
double radius;
double area(double r) { return 3.1416*r*r; }
};
```

```
class Cylinder {
public:
    double volume(Circle &c, double r, double h) {
        double a = c.area(r); // area function is private in Circle class
        return a*h ;
    };
};

void main() {
    double v, r = 5, h = 10 ;
    Circle c;
    Cylinder y ;
    v = y.volume(c, r, h) ;
    cout << "cylinder volume = " << v << endl ;
    // The program will output: cylinder volume = 785.4
}
```

Now we will examine the class definition in the Queue example given in Section 3.1. In this example, we define a Queue class that has several data and function members. There is one data member that is private. There are three data members that are protected. All function members are declared as public so that they can be accessed by all functions in the program.

In the previous chapter, we discussed that a C structure consists of a number of data members. As you can see in the definition of a C++ class, the C structure is a special case of a class when:

- there are only data members and no member functions;
- all members are public members.

If you are familiar with Java, you can see that the class definitions in the two languages are similar. However, C++ allows you to put the implementation part of a member function outside the class to separate the specification (function declaration) from the implementation (the body of the function) by using a scope resolution operator.

### 3.2.2 Scope resolution operator

In Java, implementations of member functions (methods) are always within the class definition. In C++, they can be inside the class definition (for short functions) or outside the class definition (for longer functions). It is more efficient to have function implementations in the class because we save the time needed to jump to another memory area to access the implementations. However, it is structurally clearer to separate the implementation from the specification.

If the implementation of a function is outside the class, we must specify the class to which the implementation belongs. The scope resolution operator in C++ serves this purpose. It consists of the class name and two consecutive colons. Generally, the format is

```
return_type class_name::function_name(parameters) (implementation);
```

For the Queue example we discussed above, we put the shorter functions enqueue and dequeue in the class, while putting the longer function's implementation outside the class using the scope resolution operator, that is "Queue::" as shown in the code below.

```
bool Queue::compact(void) { // Queue:: is the scope resolution operator
    if (front == 0) {
```

```
cout<<"Error: Queue overflow"<<endl;
return false;
}
else {
for (int i=0;i<rear-front;i++)
buffer[i]=buffer[i+front];
rear = rear - front;
front = 0;
return true;
}
}
```

For much longer implementation, it makes the structure better to put the body of a member function outside the class definition, if the implementation is very long (e.g., over a hundred lines).

### 3.2.3 Objects from a class

Like a structure in C, a class in C++ can be used to declare variables. The variable declared by a class is called an **object** of the class. For example:

```
Queue r; // r is a variable (object) of Queue class.
Queue *s; // s is a pointer to a Queue variable.
r.enqueue(25); // push/add a number into the Queue variable
x = r.dequeue(); // pop/remove the front element from the Queue variable
s = new Queue; // create a heap object of the Queue and link it to s
s->enqueue(25); // push a number into the object pointed to by s
y = s->dequeue(); // pop the front element from the Queue object.
```

As can be seen in this example, we can allocate memory for a variable (object) from the stack or from the heap. In this example, we declare `r` as a variable of Queue class. The variable obtains memory (or the object is created) from the stack during the compilation. We can immediately push an integer into the `r` object by the `r.enqueue(int)` operation.

On the other hand, variable `s` is not an object of the `Queue` class. It is a pointer to a `Queue` object from the heap. The object is dynamically created by a `new` operation:

```
s = new Queue();
```

Having created object, we push an integer into the object linked to `s` by the `s->enqueue(int)` operation.

### 3.2.4 Definition of constructor and destructor

A **constructor** in a class is a special member function whose name is the same as the class name. A constructor is used to automatically initialize objects when an object is created. We can also define multiple constructors with different numbers of parameters or different types of parameters. Defining two or more functions with the same name is called **overloading**. As long as these functions have different parameter lists, they are considered different functions by the compiler.

A **destructor** is a special member function whose name is the same as the class name but prefixed by the tilde character "~". The tilde character is often used for complement operation, suggesting that the destructor is the complement operation of the constructor. A destructor is used to delete objects (collect
