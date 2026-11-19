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

+   - there are only data members and no member functions;
+   - all members are public members.

If you are familiar with Java, you can see that the class definitions in the two languages are similar. However, C++ allows you to put the implementation part of a member function outside the class to separate the specification (function declaration) from the implementation (the body of the function) by using a scope resolution operator.

# 3.2.2 Scope resolution operator

In Java, implementations of member functions (methods) are always within the class definition. In C++, they can be inside the class definition (for short functions) or outside the class definition (for longer functions). It is more efficient to have function implementations in the class because we save the time needed to jump to another memory area to access the implementations. However, it is structurally clearer to separate the implementation from the specification.

If the implementation of a function is outside the class, we must specify the class to which the implementation belongs. The scope resolution operator in C++ serves this purpose. It consists of the class name and two consecutive colons. Generally, the format is

```
return_type class_name::function_name(parameters) (implementation);
```

For the Queue example we discussed above, we put the shorter functions enqueue and dequeue in the class, while putting the longer function's implementation outside the class using the scope resolution operator, that is "Queue::," as shown in the code below.

```
bool Queue::compact(void) { // Queue:: is the scope resolution operator
    if (front == 0) {
```