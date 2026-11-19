

C *cp = new C();
// Move pointer downwards
cout << "Use ap to print \n";
ap = bp;
ap->display(); // Use ap to call the display method in B
ap = cp;
ap->display(); // Use ap to call the display method in C
// Move pointer upwards
// cp = bp; // Without casting, this line will cause an error
cout << "\nUse cp to print \n";
cp = static_cast<C*>(objA); // use static_cast
cp->display(); // Use cp to call the display method in A
cp = static_cast<C*>(bp); // use static_cast
cp->display(); // Use cp to call display method in B
}

The output of the code is shown as follows:

![](img/2d62ff58ee858b9744f03ead2bbceaf2_209_0.png)

## 3.5 Function and Operator Overloading

Overloading is a useful feature allowing programmers to define and apply the same function name or operator name to different type of data. C++ allows both function overloading and operator overloading.

### 3.5.1 Function overloading

Function overloading: This is a feature of all object-oriented programming languages. It allows programmers to define multiple functions with the same name. However, these overloaded functions must have at least one parameter that has a different type, so that the compiler can differentiate which function to bind when a function call is made. The compiler treats them as different functions.

At the beginning of the chapter, we discussed constructor overloading. Overloading can be applied to any function in C++. In the Queue example, we have the following function:

```
void enqueue(int v) { // add an element at the end of the queue
    if (rear < queue_size)
        buffer[rear++] = v;
    else
        if (compact())
            buffer[rear++] = v;
}
```

We can define an overloaded function:

```
void enqueue(double v) {
    if (rear < queue_size)
        buffer[rear++] = v;
    else
        if (compact())
            buffer[rear++] = v;
}
```

These two functions have exactly the same functionality, but they deal with different types of values. Overloading is widely used in defining the same functions for different types of data.

Overloaded functions require to have different parameter lists. It is unfortunate that different return types cannot be used for overloading. For example, in the Queue example, we defined the function:

```
int dequeue(void) { // return and remove the 1st element from the queue
    if (front < rear)
        return buffer[front++];
    else { cout << "Error: Queue empty" << endl; return -1; }
}
```

We cannot define the following overloaded function:

```
double dequeue(void) {
    if (front < rear)
        return buffer[front++];
    else { cout << "Error: Queue empty" << endl; return -1; }
}
```

The compiler will throw an error, as this function has the same parameter as the int dequeue(void) function. Both Java and C++ have the same definition of overloading.

What is the benefit of defining overloaded functions? It is more convenient for the users to call the overloaded functions. Without function overloading feature, we would have to write two different functions such as enqueueInt(int v) and enqueueDouble(double v), and the caller must use the correct function name with the parameter types. With the overloading feature, the user can call the same function using different parameter types.

Overloading allows us to have multiple constructors. Recall that a constructor must have the same name as the class. Without overloading, we can have one constructor only. A destructor cannot be overloaded, because a destructor cannot have any parameters or a return value. Two destructors could not be differentiated by the compiler.

### 3.5.2 Operator overloading

An operator in C++ is a built-in function that is often defined using a symbol name and the mathematical style. For example, +, -, *, /, <, ++, >>, and <<. These operators are predefined for primitive types of data. For example, +, -, *, and / are defined for numerical types, such as int and double. It is very convenient that we can overload these operators to user-defined object types. For example:

- Define a string assignment operator to allow string1 = string2; instead of using strcpy(string1, string2);
- Define a string comparison operator to allow string1 >= string2, instead of using strcmp(string1, string2);
- Define + operator on an object rectangleArea(length, width) to allow the addition of two objects: rectangleArea(3, 5) + rectangleArea(2, 6), and define a comparison operator < to allow the comparison: rectangleArea(3, 5) < rectangleArea(2, 6);
- Define + operator to add one to a Date(year, month, day) with a number (of days), and to compare two date objects: Date(2016, 10, 23) < Date(2016, 8, 31);

According to a language’s orthogonality, if one operator can be overloaded, all the operators should be able to overloaded. Most of the C and C++ operators can be overloaded. However, due to their nature, there are some operators that cannot be overloaded. Table 3.3 lists a few such operators.

| Operator | Description | Example |
|---|---|---|
| :: | Scope resolution operator (C++ only) | Queue::enqueue(int v); |
| . | Object member selector through value semantics | Contact.name |
| .* | Member of object Contact selected by pointer-to-member name | Contact.*name |
| ?: | Ternary conditional | ((a==0) ? -a : a) |
| sizeof | Size of an object | sizeof(Contact) |
| static_cast | Static cast for simple variables | static_cast <double>(i); |
| dynamic_cast | Static cast for pointers with inheritance relation | dynamic_cast<Contact*>(p) |
| reinterpret_cast | For converting between different objects | reinterpret_cast<type>(a) |

Table 3.3. Operators that cannot be overloaded.

In this section, we will define a few overloaded operators for object types in two examples. In the first example, we define three operators: +, -, and < on the user-defined cylinder object. In the second example, we define prefix ++d operator and postfix d++ on user-defined Days objects.

In the first example, we define the add operator overloading as follows:

```
Cylinder operator+(const Cylinder &c)
```

The first part is the return type of the operator. It returns a Cylinder object. The second part operator+ define the operator name is +. The operator is defined as a class member, and it adds a class member with the parameter. Thus, only one parameter is defined in the parameter list. We use &c to specify the parameter-passing mechanism call-by-alias. The - operator is defined in the same way. We defined the relational operator > as follows:

```
bool operator>(const Cylinder &c)
```

To define relational operator, such as greater than, greater than or equal to, we will specify the return type as bool.

```
#define _USE_MATH_DEFINES
#include <iostream>
#include <cmath>
using namespace std;
class Cylinder {
private:
    double radius;       // radius of cylinder
    double height;       // height of cylinder
public:
    double getVolume(void) {
        return M_PI * radius * radius * height; // M_PI defined in <cmath>
    }
    void setRadius(double r) {
        radius = r;
    }
    void setHeight(int h) {
        height = h;
    }
    // Overload + operator to add two Cylinder objects.
    Cylinder operator+(const Cylinder &c) {
        Cylinder cylinder;
        cylinder.radius = this->radius + c.radius;
        cylinder.height = this->height + c.height;
        return cylinder;
    }
    // Overload - operator to subtract two Cylinder objects.
    Cylinder operator-(const Cylinder &c) {
        Cylinder cylinder;
        cylinder.radius = this->radius - c.radius;
        cylinder.height = this->height - c.height;
        return cylinder;
    }
    // Overload - operator > (greater than of two Cylinder objects.
    bool operator>(const Cylinder &c) {
        Cylinder cylinder; double vol0, vol1;
        vol0 = this->getVolume();
        vol1 = cylinder.getVolume();
        if (vol0 > vol1) return true;
        else return false;
    }
};
int main() {
    Cylinder cylinder1, cylinder2, cylinder3;
    double volume = 0.0;
    // cylinder1 and cylinder2 initialization
    cylinder1.setRadius(5.0); cylinder1.setHeight(5.0);
    cylinder2.setRadius(4.0); cylinder2.setHeight(10.0);
    // get and print volumes of cylinder1 and cylinder2
    volume = cylinder1.getVolume();
```

