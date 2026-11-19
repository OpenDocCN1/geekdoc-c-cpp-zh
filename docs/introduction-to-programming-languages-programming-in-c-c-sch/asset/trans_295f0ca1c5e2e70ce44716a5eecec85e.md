

```
public:
Color(string color) {
    name = color;
}
}
class Shape {
protected:
    int width, height;
    string *shapeName;
    Color *color;
public:
    Shape(int edge = 0, const char *name = "Shape") {
        width = edge;
        shapeName = new string(name);
        color = NULL;
    }
~Shape() {
    delete shapeName;
}
int area() {
    cout << "Called Shape's area." << endl;
    return 0;
}
virtual void print_name() {
    cout << "I am a " << *shapeName << endl;
}
virtual void print_color() = 0;
};
class Rectangle : public Shape {
public:
    Rectangle(int rectWidth = 0, int rectHeight = 0) : Shape(rectWidth,
    "Rectangle") {
        height = rectHeight;
        color = new Color("Red");
    }
~Rectangle() {
    delete color;
}
int area() {
    cout << "Called Rectangle's area." << endl;
    return (width * height);
}
void print_name() {
    cout << "I am a: " << width << " x" << height << " " << *shapeName
<< endl;
}

void print_color() {
    if (color != NULL)
        cout << "I am " << color->name << endl;
}
}

class Triangle : public Shape {
public:
    Triangle(int triBase = 0, int triHeight = 0) : Shape(triBase, "Triangle")
    {
        height = triHeight;
        color = new Color("Blue");
    }

    ~Triangle() {
        delete color;
    }

    int area() {
        cout << "Called Triangle's area." << endl;
        return (width * height / 2);
    }

    void print_name() {
        cout << "I am a: " << *shapeName << " with a right angle" << endl;
    }

    void print_color() {
        if (color != NULL)
            cout << "I am " << color->name << endl;
    }
}

int main(int argc, char *argv[]) {
    Shape *shape;
    Rectangle rect(12, 7);
    Triangle tri(15, 8);
    rect.area();
    tri.area();
    shape = &rect;
    shape->print_name();
    shape->area();
    shape->print_color();
    shape = &tri;
    shape->print_name();
    shape->area();
    shape->print_color();
}
return 0;
}
```

The output of the program is given as follows:

![](img/2d62ff58ee858b9744f03ead2bbceaf2_190_0.png)

In the base class of the program, print_name function is defined as virtual, and the same function is redefined in the Rectangle and Triangle class to print different information.

You can also define an **abstract function**, an interface, or a **pure virtual function**, by assigning the virtual function to 0. In the base class of the program, the print_color function is an abstract function:

```
virtual void print_color() = 0;
```

An abstract function must be overridden in the derived classes. If a class contains an abstract function, the class is an **abstract class** and it cannot be used to instantiate an object. It can only be used to derive new classes. In this example, Shape class is an abstract class.

## 3.4.3 Inheritance and hierarchy

Assume that we are developing a database for a university to hold personnel information of students and employees. We break the information to be stored into multiple classes and organize the classes in a hierarchy using inheritance. As shown in Figure 3.7, the class Personnel is the root of the inheritance tree. Classes Student and Employee inherit Personnel. Classes Faculty, Staff, and Consultant inherit Employee, etc. In each class, a number of members are defined. According to the inheritance principle, a child (derived) class will inherit the members of its parent (base) class and, in turn, its grandchild class, great grandchild class, etc.

In Figure 3.7, the display() function in each node will print each data member in the class. Since each class has different data members, we have to write a different display function in each class. It is thus defined as a virtual function. Of course, we could use different names in different classes. However, we will shortly see that it is a much better way to redefine the display function than to use different names.

C++ also supports **multiple inheritances**, that is, a class can inherit members from more than one class. The need for multiple inheritances arises when a class has an _is-a_ relation with multiple classes. For example, the Consultant class inherits the Employees and ConsultingCo classes, as shown in Figure 3.7. Syntactically, the use of multiple inheritances is simple; we simply list the classes from which the derived class wants to inherit. For example, using the multiple inheritances, we defined the Consultant class as follows:

```
class Consultant: public Employee, public ConsultingCo // inherit two classes
... // new members here
}
```

### Figure 3.7. Organizing classes in a hierarchy.

However, the semantics of multiple inheritances are complex and error prone. Inheritance must be used with caution. In this example, the Consultant class inherits from two classes that are not in the same inheritance hierarchy. If a class inherits two classes in the same hierarchy, we must use a virtual base class to avoid the duplication of members in the derived class. For example, assume we have a TA (teaching assistant) class that inherits from Employee and Student classes. We must define the Personnel class as a virtual base class. Then, when we derive the Employee and Student classes, the members in Personnel (i.e., name, id, etc.) will not be doubly copied into the TA class through Employee and Student, as shown in the following piece of code:

```
class Personnel {
  // members
};
class Employee : virtual public Personnel {
  // members
};
class Student : virtual public Personnel {
  // members
};
class TA : public Employee, public Student {
  // Member list
};
void main() {
  ...
}
```

Please note that we defined two classes, Contact and PersonnelNode, which do not have the inheritance or is-a relation with other classes. Containment relation is used to relate them to a class in the hierarchy. Class Contact is contained in the class Personnel, and class PersonnelNode contains a Personnel class.

We could put a particular member in different classes. The principle is to put a member in a class where all its derived classes share the member. For example, features like name, id, and birthday that everyone shares should be in the Personnel class that is the root of the hierarchy.

A C++ implementation of a part of the hierarchy in Figure 3.7 is given below. The program includes the classes Contact, Personnel, Employee, Faculty, ConsultingCo, Consultant, PersonnelNode, and a list of global functions. In the global functions, the menu function allows users to select desired operations (e.g., insertion of a new node and printing the node information). Different insertion functions are used to create a new object of different classes and insert it into the linked list. A single remove() function deletes an object of any class from the linked list and garbage-collects the memory allocated to the object using an explicit delete operation. The display_all() function displays the object information stored in the linked list. The display_all() function will call the polymorphic member functions defined in each class to display class-specific information. More details of the program are given as comments in the program.

The purpose of this program is to illustrate:

- **Class definition**: public, protected, and private members, and use public member functions to access private members.
- **Class inheritance and hierarchy**: Employee inherits Personnel and Faculty inherits Employee;
- **Multiple inheritance**: Consultant inherits Employee and ConsultingCo classes.
- **Class containment**: Personnel class contains Contact class, and PersonnelNode class contains Personnel class.
- **Constructor**: The constructor is defined in every class. The constructor of a derived class can call the constructor of the base class.
- **Destructor**: Destructors are defined in Personnel, Employee, and Faculty classes. The destructor of a derived class cannot call the destructor of the base class. It has to repeat the statements if it wants to perform the same operations.
- **Explicit garbage collection**: Objects created in the insertion functions have to be deleted (garbage-collected) explicitly. The program contains a remove() function. Heap objects created in the insertion functions are explicitly deleted using the delete function.
- **Polymorphism**: Polymorphic pointer: Use a pointer to Personnel class object to access objects of derived classes. Polymorphic function: display() function is defined as virtual and a different function is called when the polymorphic pointer points to a different class object.
- **Linked list**: In the PersonnelNode class, a pointer pNext to PersonnelNode (itself) is declared. The pointer forms the links of the linked list.
- **Global functions**: Member functions in each class are associated with the object of the class. Global functions are not associated with any class and can be called anywhere in the program.
- **Global variable**: head is defined as a global variable that holds the starting address of the linked list; sometimes called a head pointer.
- **Static local variable**: In the constructor of the Personnel class, a static local variable idCounter is declared to hold the current ID number that has been issued. The static qualifier

