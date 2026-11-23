
```cpp
{
    if (number_used == max_number)
    {
        cout << "Adding to a full array.\n";
        exit(1);
    }
    else
    {
        a[number_used] = new_entry;
        number_used++;
    }
}
```

```cpp
PartFilledArray::PartFilledArray
(const PartFilledArray& object)
: max_number(object.max_number),
  number_used(object.number_used)
{
    a = new double[max_number];
    for (int i = 0; i < number_used; i++)
        a[i] = object.a[i];
}
```

```cpp
void PartFilledArray::operator =
(const PartFilledArray& right_side)
{
    if (right_side.max_number > max_number)
    {
        delete [] a;
        max_number = right_side.max_number;
        a = new double[max_number];
    }
    number_used = right_side.number_used;
    for (int i = 0; i < number_used; i++)
        a[i] = right_side.a[i];
}
```

```cpp
PartFilledArray::~PartFilledArray()
{
    delete [] a;
}
```

```cpp
class PartFilledArrayWMax : public PartFilledArray
{
    public:
        PartFilledArrayWMax(int array_size);
        PartFilledArrayWMax(const PartFilledArrayWMax& object);
        ~PartFilledArrayWMax();
        void operator = (const PartFilledArrayWMax& right_side);
        void add_value(double new_entry);
        double get_max();
    private:
        double max_value;
};
```

```cpp
PartFilledArrayWMax::PartFilledArrayWMax(int array_size)
: PartFilledArray(array_size)
{
    //Body intentionally empty.
    //Max_value uninitialized, since there
    //is no suitable default value.
}
```

```cpp
/*
Note that the following does not work, because it calls the
default constructor for PartFilledArray, but PartFilledArray
has no default constructor:
PartFilledArrayWMax::PartFilledArrayWMax(int array_size)
: max_number(array_size), number_used(0)
{
    a = new double[max_number];
}
*/
```

```cpp
PartFilledArrayWMax::PartFilledArrayWMax
(const PartFilledArrayWMax& object)
: PartFilledArray(object)
{
    if (object.number_used > 0)
    {
        max_value = a[0];
        for (int i = 1; i < number_used; i++)
        if (a[i] > max_value)
        max_value = a[i];
    }//else leave max_value uninitialized
}
```

```cpp
//This is equivalent to the default destructor supplied
//by C++, and so this definition can be omitted.
//But, if you omit it, you must also omit the destructor
//declaration from the class definition.
PartFilledArrayWMax::~PartFilledArrayWMax()
{
    //Intentionally empty.
}
```

```cpp
void PartFilledArrayWMax::operator =
(const PartFilledArrayWMax& right_side)
{
    PartFilledArray::operator =(right_side);
    max_value = right_side.max_value;
}
```

```cpp
//Uses iostream and cstdlib:
void PartFilledArrayWMax::add_value(double new_entry)
{
    if (number_used == max_number)
    {
        cout << "Adding to a full array.\n";
        exit(1);
    }
    if ((number_used == 0) || (new_entry > max_value))
        max_value = new_entry;
    a[number_used] = new_entry;
    number_used++;
}

double PartFilledArrayWMax::get_max()
{
    return max_value;
}
```

- 11. The output would change to Discounted item is not cheaper.
- 12. There would be no member to assign to the derived class's added members.
- 13. Although it is legal to assign a derived class object to a base class variable, this discards the parts of the derived class object that are not members of the base class. This situation is known as the slicing problem.
- 14. If the base class function carries the virtual modifier, then the type of the object to which the pointer was initialized determines whose member function is called. If the base class member function does not have the virtual modifier, then the type of the pointer determines whose member function is called.

## PROGRAMMING PROJECTS

Visit www.myprogramminglab.com to complete many of these Programming Projects online and get instant feedback.

![](img/298fcbdcc3d8829b3c53e1cb0b8e9bd9_888_0.png)

- 1. Write a program that uses the class SalariedEmployee in Display 15.4. Your program is to define a class called Administrator, which is to be derived from the class SalariedEmployee. You are allowed to change private in the base class to protected: You are to supply the following additional data and function members: A member variable of type string that contains the administrator's title (such as Director or Vice President).

  A member variable of type string that contains the company area of responsibility (such as Production, Accounting, or Personnel).

  A member variable of type string that contains the name of this administrator's immediate supervisor.

  A protected: member variable of type double that holds the administrator's annual salary. It is possible for you to use the existing salary member if you did the change recommended earlier.

  A member function called set_supervisor, which changes the supervisor name.

  A member function for reading in an administrator's data from the keyboard.

  A member function called print, which outputs the object's data to the screen.

  An overloading of the member function print_check() with appropriate notations on the check.

- 2. Add temporary, administrative, permanent, and other classifications of employees to the hierarchy from Displays 15.1, 15.3, and 15.4. Implement and test this hierarchy. Test all member functions. A user interface with a menu would be a nice touch for your test program.

![](img/298fcbdcc3d8829b3c53e1cb0b8e9bd9_889_0.png)

- 3. Give the definition of a class named Doctor whose objects are records for a clinic's doctors. This class will be a derived class of the class Salaried-Employee given in Display 15.4. A Doctor record has the doctor's specialty (such as "Pediatrician," "Obstetrician," "General Practitioner," etc., so use type string) and office visit fee (use type double). Be sure your class has a reasonable complement of constructors, accessor, and mutator member functions, an overloaded assignment operator, and a copy constructor. Write a driver program to test all your functions.

- 4. Create a base class called Vehicle that has the manufacturer's name (type string), number of cylinders in the engine (type int), and owner (type Person, given below). Then create a class called Truck that is derived from Vehicle and has additional properties: the load capacity in tons (type double since it may contain a fractional part) and towing capacity in pounds (type int). Be sure your classes have a reasonable complement of constructors, accessor, and mutator member functions, an overloaded assignment operator, and a copy constructor. Write a driver program that tests all your member functions.

The definition of the class Person follows. The implementation of the class is part of this Programming Project.

```cpp
class Person
{
public:
    Person();
    Person(string the_name);
    Person(const Person& the_object);
    string get_name() const;
    Person& operator = (const Person& rt_side);
    friend istream& operator >>(istream& in_stream,
        Person& person_object);
    friend ostream& operator <<(ostream& out_stream,
        const Person& person_object);
private:
    string name;
};
```

- 5. Define a Car class that is derived from the Vehicle class given in Programming Project 4. Define a class called SportsCar that is derived from Car class. Be creative in choosing member variables and functions. Write a driver program to test the Car and SportsCar classes. (No pun intended.)

- 6. Give the definition of two classes, Patient and Billing, whose objects are records for a clinic. Patient will be derived from the class Person given in Programming Project 4. A Patient record has the patient's name (inherited from the class Person) and a primary physician, of type Doctor defined in Programming Project 4. A Billing object will contain a Patient object, a Doctor object, and an amount due of type double. Be sure your classes have a reasonable complement of constructors, accessor, and mutator member functions, an overloaded assignment operator, and a copy constructor. First write a driver program to test all your member functions, and then write a test program that creates at least two patients, at least two doctors, and at least two Billing records, then prints out the total income from the Billing records.

- 7. Consider a graphics system that has classes for various figures—rectangles, squares, triangles, circles, and so on. For example, a rectangle might have data members for height, width, and center point, while a square and circle might have only a center point and an edge length or radius, respectively. In a well-designed system, these would be derived from a common class, Figure. You are to implement such a system.

The class Figure is the base class. You should add only Rectangle and Triangle classes derived from Figure. Each class has stubs for member functions erase and draw. Each of these member functions outputs a message telling what function has been called and what class of the calling object is. Since these are just stubs, they do nothing more than
