```
return 0;
}
```

The output of the program is given as follows:

![](bbox=[0.3, 0.16, 0.67, 0.25])

In the base class of the program, print_name function is defined as virtual, and the same function is redefined in the Rectangle and Triangle class to print different information.

You can also define an **abstract function**, an interface, or a **pure virtual function**, by assigning the virtual function to 0. In the base class of the program, the print_color function is an abstract function:

```
virtual void print_color() = 0;
```

An abstract function must be overridden in the derived classes. If a class contains an abstract function, the class is an **abstract class** and it cannot be used to instantiate an object. It can only be used to derive new classes. In this example, Shape class is an abstract class.

# 3.4.3 Inheritance and hierarchy

Assume that we are developing a database for a university to hold personnel information of students and employees. We break the information to be stored into multiple classes and organize the classes in a hierarchy using inheritance. As shown in Figure 3.7, the class Personnel is the root of the inheritance tree. Classes Student and Employee inherit Personnel. Classes Faculty, Staff, and Consultant inherit Employee, etc. In each class, a number of members are defined. According to the inheritance principle, a child (derived) class will inherit the members of its parent (base) class and, in turn, its grandchild class, great grandparent class, etc.

In Figure 3.7, the display() function in each node will print each data member in the class. Since each class has different data members, we have to write a different display function in each class. It is thus defined as a virtual function. Of course, we could use different names in different classes. However, we will shortly see that it is a much better way to redefine the display function than to use different names.

C++ also supports **multiple inheritances**, that is, a class can inherit members from more than one class. The need for multiple inheritances arises when a class has an _is-a_ relation with multiple classes. For example, the Consultant class inherits the Employees and ConsultingCo classes, as shown in Figure 3.7. Syntactically, the use of multiple inheritances is simple; we simply list the classes from which the derived class wants to inherit. For example, using the multiple inheritances, we defined the Consultant class as follows:

```
class Consultant: public Employee, public ConsultingCo // inherit two classes
... // new members here
}
```