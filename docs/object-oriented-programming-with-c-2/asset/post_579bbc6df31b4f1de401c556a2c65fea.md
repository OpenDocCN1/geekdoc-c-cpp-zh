
```cpp
int k;
};

class beta : protected alpha
{
public:
    void set()
    {
        j = 20;
        k = 30;
    }
    void display()
    {
        cout << "Within display() of beta \n";
        cout << "j = " << j;
        cout << "k = " << k;
    }
};

class gamma : protected beta
{
public:
    void show()
    {
        cout << "Within show() of gamma \n";
        cout << "j = " << j;
        cout << "k = " << k;
    }
};
```

The class alpha has a protected member i and a public member j of int type. The class beta is protectedly derived from the class alpha. As a result, both i and j of alpha class become protected members of beta class. Within the beta class, the member function set() assigns values to both i and j, and the member function display() displays the values of both i and j. The class gamma is derived from beta. Within gamma the members i and j can still be accessed. The member function show() of gamma displays both the values.

## 16.16 Accessibility of Base Class Members in Derived Classes

The following table depicts the accessibility of the base class members with different access specifiers in derived classes when derived publicly, privately and protectedly.

| Base class access mode | Public derivation | Private derivation | Protected derivation |
|---|---|---|---|
| public | public | private | protected |
| private | not inheritable | not inheritable | not inheritable |
| protected | protected | private | protected |

## 16.17 Containership and Delegation

The containership is another way of reusing existing code. In this case objects of one class are made the members of another class. Suppose A is a class and a is an object of the class. In another class, say B, the object a can be made a member. As a result of this, the code in class A is reused in the class B as well. Since the class B contains an instance of class A, it is said to exhibit “Has a Relationship”. It is also said that the class A has delegated some responsibility to the object a and, thus, exhibits delegation phenomenon.

## Program 16.17 To Illustrate Containership

```cpp
#include <iostream.h>

class time
{
private:
    int h, m, s;
public:
    void get();
    void display();
};

void time :: get()
{
    cout << "Enter hours, minutes and seconds \n";
    cin >> h >> m >> s;
}

void time :: display()
{
    cout << h << ":" << m << ":" << s << "\n";
}

class date
{
private:
    int d, m, y;
    time t;
public:
    void get();
    void display();
};

void date :: get()
{
    cout << "Enter day, month and year \n";
    cin >> d >> m >> y;
    t.get();
}

void date :: display()
{
    cout << d << "/" << m << "/" << y << "\n";
    t.display();
}

int main(void)
{
    date dt;
    dt.get();
    dt.display();
    return 0;
}
```

### Input-Output

Enter day, month and year
12 4 2000
Enter hours, minutes and seconds
11 34 25
12/4/2000
11:34:25

### Explanation

In Program 16.17, an object of time is made a member of the class date thereby making the code of time class reusable in the date class. An object of date type comes packaged with member data of both time and date classes.

The member data of the date class and those of the object t of time type are accepted through the function:

```cpp
void date :: get()
{
    cout << "Enter day, month and year \n";
    cin >> d >> m >> y;
    t.get();
}
```

The member data of the date class and those of the object t of time type are displayed through the function:

```cpp
void date :: display()
{
    cout << d << "/" << m << "/" << y << "\n";
    t.display();
}
```

## 16.18 When to Inherit

Anytime we build a new class, we should determine whether we can use the preexisting class as a base class. Many a time, we find classes that provide almost the right behaviour. These are the candidate classes to inherit from. We can inherit all the desired features and disable the unwanted ones. Disabling the unwanted functions in the base class is done using function overriding. We try to inherit as many features as possible from the already existing classes. This reduces both the size of the program code and the time required for debugging.

## 16.19 What can not be Inherited?

As in real life, even in C++ also not everything can be passed on through inheritance. The following can not be inherited:

- Constructors
- Destructor
- User-defined new operators
- User-defined assignment operators
- Friend relationships.

## SUMMARY

- The concept of inheritance enables us to reuse existing code and also supports hierarchical growth of a program.
- Inheritance is implemented through classes. The class which inherits the features of another class is called the derived class. The class which is inherited from the derived class is called the base class.
- There are different types of inheritance. They are: single level inheritance, multiple inheritance, multilevel inheritance, hierarchical inheritance and hybrid inheritance.
- The single level inheritance is the trivial one, which involves one base class and one derived class.
- Multiple inheritance has multiple base classes and one derived class.
- Multilevel inheritance has a chain of classes in which derived class for one class becomes the base class for another class in the inheritance path.
- Hierarchical inheritance has one base class and more than one derived class.
- Hybrid inheritance is the combination of two or more of the other types of inheritance.
- Multipath inheritance involves a class having more than one path for inheriting the features of its grand parent class.
- Virtual base class resolves the ambiguity that arises in the case of multipath inheritance.
- The features of inner classes also can be inherited in addition to the outer class into the derived classes.
- Pointers to base classes can also point to derived class objects.
- Virtual functions are those member functions in the base classes defined with the keyword virtual in their header. By being virtual, they make way for runtime polymorphism.
- Pure virtual functions are the virtual functions with no body of their own and their prototypes are equated to zero.
- Abstract class is one the instances of which are not created, but used in the class hierarchy.
- The assignment of an object of derived class to an object of base type leads to object slicing.
- In the inheritance hierarchy, the execution of constructor in the base class is followed by that of the constructor in the derived class. But, the order of destructors’ execution is reverse.
- The derived class’ destructor executes first and later the base class’ destructor.
- When a pointer to base class type is used to deal with an object of derived type, at the time of destruction of the derived object, only the destructor in the base class executes, which is not acceptable. So, virtual destructor is used to ensure that the destructor in the derived class executes first and then the destructor in the base class.
- When a class is publicly derived, the public and protected members of the base class become the public and protected members of the derived class respectively.
- When a class is privately derived, the public and protected members of the base class become the private members of the derived class.
- When a class is protectedly derived, the public and protected members of the base class become the protected members of the derived class.
- In all the above three cases, the private members of the base class are not inherited at all into the derived class.
- Containership is another way of reusing code, where objects of one class are made the members of another class. Here the objects of some class, which are made the members of another class are said to have been entrusted with some responsibility (implemented through their member data and member functions) to carry out. This is called delegation. Constructors, destructors, user-defined new operators, user-defined assignment operators and friend relationships can not be inherited.

## REVIEW QUESTIONS

- 16.1 What is inheritance?
- 16.2 What are the advantages offered by inheritance?
- 16.3 What is the use of protected access specifier?
- 16.4 Define single level inheritance. Give an example.
- 16.5 Define multiple inheritance. Give an example.
- 16.6 What is function overriding?
- 16.7 What is multilevel inheritance? Give an example.
- 16.8 What is hybrid inheritance? Give an example.
- 16.9 In inheritance relationship, what is the order of construction and destruction?
- 16.10 What is private inheritance?
- 16.11 What is public inheritance?
- 16.12 What is protected inheritance?
