# Classes and Objects

A class is a type whose variables are objects. These objects can have both member variables and member functions. The syntax for a class definition is as follows.

# SYNTAX

```
class Class_Name
{
public:
    Member_Specification_1
    Member_Specification_2
    .
    .
    .
    Member_Specification_n
private:
    Member_Specification_n+1
    Member_Specification_n+2
    .
    .
    .
};
```

Each Member_Specification_i is either a member variable declaration or a member function declaration. (Additional public and private sections are permitted.)

# EXAMPLE

```
class Bicycle
{
public:
    char get_color();
    int number_of_speeds();
    void set(int the_speeds, char the_color);
private:
    int speeds;
    char color;
};
```

Once a class is defined, an object (which is just a variable of the class type) can be declared in the same way as variables of any other type. For example, the following declares two objects of type Bicycle:

```
Bicycle my_bike, your_bike;
```