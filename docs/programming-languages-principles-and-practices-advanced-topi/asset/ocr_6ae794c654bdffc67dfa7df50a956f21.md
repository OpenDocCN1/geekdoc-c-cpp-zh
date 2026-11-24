difficult to integrate, and C++ and Java remain somewhat solitary examples of languages that attempt an integration of the two concepts. As we have noted, Smalltalk and many other object-oriented languages imitate parametric polymorphism using the based-object approach, but this removes the security of static typing from code that uses this form of polymorphism (a similar style of programming is possible in C++ using void* pointers, which also circumvents static type checking).

# 5.6 Implementation Issues in Object-Oriented Languages

In this section, we discuss a few of the issues encountered when implementing an object-oriented language. We also present several methods that allow object-oriented features to be implemented in an efficient way. Since these are primarily issues of efficient code generation by a compiler, they are less applicable to a dynamic, primarily interpreted language such as Smalltalk.

# 5.6.1 Implementation of Objects and Methods

Typically, objects are implemented exactly as record structures would be in C or Ada, with instance variables representing data fields in the structure. For example, an object of the following class (using Java syntax):

```
class Point{
...
public void moveTo(double dx, double dy){
x += dx;
y += dy;
}
...
private double x,y;
}
```

could be allocated space for its instance variables x and y just like the structure:

```
struct{
double x;
double y;
};
```

by allocating space for x and y sequentially in memory, as shown in Figure 5.12.

![](bbox=[0.41, 0.79, 0.53, 0.85])

Figure 5.12: Space allocated for a C struct