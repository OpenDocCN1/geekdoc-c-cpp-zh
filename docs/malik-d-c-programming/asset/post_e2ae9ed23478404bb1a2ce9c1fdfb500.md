
Look closely at the output of the statements in Lines 7 and 9 (the last two lines of output). In Line 9, because the formal parameter p is a value parameter, the member variables of dog are copied into the corresponding member variables of p. However, because p is an object of base type petType, it has only the one member variable name. Consequently, only the member variable name of dog is copied into the member variable name of p. Moreover, the statement p.print(); in the function callPrint executes the function print of the base class petType, not of the derived class dogType. Therefore, the last line of the output shows only the value of name (the member variable of dog).

NOTE An object of the base class type cannot be passed to a formal parameter of the derived class type because it is missing the derived class "parts."

Before closing this section, we discuss another issue related to virtual functions.

Suppose that the definition of the class petType is as before, and the definition of the class dogType is modified slightly as follows:

```
class dogType: public petType
{
public:
    void print();
    void setBreed(string b = "");
    dogType(string n = "", string b = "");
private:
    string breed;
};
```

Consider the following statements:

```
petType pet("Lucky");
dogType dog("Tommy", "German Shepherd");
pet = dog;
```

C++ allows this type of assignment, that is, the values of a derived class object can be copied into a base class object. (Note that the reverse statement, that is, dog = pet; is not allowed.) Now, because the object pet has only one data member (name), only the value of the data member name of dog is copied into the data member name of pet. This is called the slicing problem. The following statement will result in a compile-time error.

```
pet.setBreed("Siberian Husky");
```

C++ offers pointers as a way to treat a dogType object as a petType object without losing the additional properties of the class dogType.

For example, suppose that you have the following statements:

```
petType *pet;
dogType *dog;

dog = new dogType("Tommy", "German Shepherd");
dog->setBreed("Siberian Husky");

pet = dog;
```

The last statement copies the value of dog, which is a reference to the object dog, into pet. So the pointer pet points to the object dog. Therefore, the output of the statement pet->print(); is: Name: Tommy, Breed: Siberian Husky

## Classes and Virtual Destructors

One thing recommended for classes with pointer member variables is that these classes should have the destructor. The destructor executes automatically when the class object goes out of scope. Thus, if the object creates dynamic memory space, the destructor can be designed to deallocate that memory space. If a derived class object is passed to a formal parameter of the base class type, the destructor of the base class executes regardless of whether the derived class object is passed by reference or by value. Logically, however, the destructor of the derived class should be executed when the derived class object goes out of scope.

To correct this problem, the destructor of the base class must be virtual. The virtual destructor of a base class automatically makes the destructor of a derived class virtual. When a derived class object is passed to a formal parameter of the base class type, then when the object goes out of scope, the destructor of the derived class executes. After executing the destructor of the derived class, the destructor of the base class executes. Therefore, when the derived class object is destroyed, the base class part (that is, the members inherited from the base class) of the derived class object is also destroyed.

If a base class contains virtual functions, make the destructor of the base class virtual.

## Abstract Classes and Pure Virtual Functions

The preceding sections discussed virtual functions. Other than enforcing run-time binding of functions, virtual functions also have another use, which is discussed in this section. Chapter 11 discussed the second principle of OOD—inheritance. Through inheritance we can derive new classes without designing them from scratch. The derived classes, in addition to inheriting the existing members of the base class, can add their own members and also redefine or override public and protected member functions of the base class. The base class can contain functions that you would want each derived class to implement. There are many scenarios when it is desirable for a class to serve as a base class for a number of derived classes; however, the derived classes may contain certain functions that may not have meaningful definitions in the base class.

Let us consider the class shape given in Chapter 11. As noted in that chapter, from the class shape, you can derive other classes, such as rectangle, circle, ellipse, and so on. Some of the things common to every shape are its center, using the center to move a shape to a different location, and drawing the shape. We can include these in the class shape. For example, you could have the definition of the class shape similar to the following:

```
class shape
{
public:
    virtual void draw();
    //Function to draw the shape.
    virtual void move(double x, double y);
    //Function to move the shape at the position
    //(x, y).
    .
    .
    .
};
```

Because the definitions of the functions draw and move are specific to a particular shape, each derived class can provide an appropriate definition of these functions. Note that we have made the functions draw and move virtual to enforce run-time binding of these functions.

This definition of the class shape requires you to write the definitions of the functions draw and move. However, at this point, there is no shape to draw or move. Therefore, these function bodies have no code. One way to handle this is to make the body of these functions empty. This solution would work, but it has a drawback. Once we write the definitions of the functions of the class shape, then we could create an object of this class and invoke the empty draw and move functions. Because there is no shape to work with, we would like to prevent the user from creating objects of the class shape. It follows that we would like to do the following two things—not to include the definitions of the functions draw and move and to prevent the user from creating objects of the class shape.

Because we do not want to include the definitions of the functions draw and move of the class shape, we must convert these functions to pure virtual functions. In this case, the prototypes of these functions are:

```
virtual void draw() = 0;
virtual void move(double x, double y) = 0;
```

Note the expression = 0 before the semicolon. Once you make these functions pure virtual functions in the class shape, you no longer need to provide the definitions of these functions for the class shape.

Once a class contains one or more pure virtual functions, then that class is called an abstract class. Thus, the abstract definition of the class shape is similar to the following:

```
class shape
{
public:
    virtual void draw() = 0;
    //Function to draw the shape. Note that this is a
    //pure virtual function.
    virtual void move(double x, double y) = 0;
    //Function to move the shape at the position
    //(x, y). Note that this is a pure virtual
    //function.
    .
    .
    .
};
```

Because an abstract class (or its implementation file) does not contain the definitions of certain functions, it is *not* a complete class and you cannot create objects of that class.

Now suppose that we derive the *class rectangle* from the *class shape*. To make *rectangle* a nonabstract class so that we can create objects of this class, the class (or its implementation file) must provide the definitions of the pure virtual functions of its base class, which is the *class shape*.

Note that in addition to the pure virtual functions, an abstract class can contain instance variables, constructors, and functions that are not pure virtual. However, the abstract class must provide the definitions of the constructor and functions that are not pure virtual. The following example further illustrates how abstract classes work.

## EXAMPLE 12-9

In Chapter 11, we defined the *class partTimeEmployee*, which was derived from the *class personType*, to illustrate inheritance. We also noted that there are two types of employees: full-time and part-time. The base salary of a full-time employee is usually fixed for a year. In addition, a full-time employee may receive a bonus. On the other hand, the salary of a part-time employee is usually calculated according to the pay rate per hour and the number of hours worked. In this example, we first define the *class employeeType*, derived from the *class personType*, to store an employee's name and ID. We include functions to set the ID and retrieve the ID. We also include pure virtual functions *print* and *calcPay* to print an employee's data, which includes the employee's ID, name, and wages.

From the class *employeeType*, we derive the *classes fullTimeEmployee* and *partTimeEmployee* and provide the definitions of the pure *virtual* functions of the class *employeeType*.
