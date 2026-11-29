
```
{
public:
int m_value;
Something() { m_value = 0; }
void resetValue() { m_value = 0; }
void setValue(int value) { m_value = value; }
int getValue() const; // note addition of const keyword here
};
```

```
int Something::getValue() const // and here
{
return m_value;
}
```

Furthermore, any const member function that attempts to change a member variable or call a non-const member function will cause a compiler error to occur. For example:

```
class Something
{
public:
int m_value ;
void resetValue() const { m_value = 0; } // compile error, const functions can't change member variables.
```

In this example, `resetValue()` has been marked as a const member function, but it attempts to change `m_value`. This will cause a compiler error.

Note that constructors cannot be marked as const. This is because constructors need to be able to initialize their member variables, and a const constructor would not be able to do so. Consequently, the language disallows const constructors.

It’s worth noting that a const object is not required to initialize its member variables (that is, it’s legal for a const class object to call a constructor that initializes all, some, or none of the member variables).

## Example

```cpp
#include<iostream>
using namespace std;

class Test {
    int value;
public:
    Test(int v = 0) {value = v;}

    // We get compiler error if we add a line like “value = 100;”
    // in this function.
    int getValue( ) const {return value;}
};

int main( ) {
    Test t(20);
    cout<<t.getValue( );
    return 0;
}
```

Output:

20

When a function is declared as `const`, it can be called on any type of object. Non-`const` functions can only be called by non-`const` objects.

For example the following program has compiler errors.

```cpp
#include<iostream>
using namespace std;

class Test {
    int value;
public:
    Test(int v = 0) {value = v;}
    int getValue() {return value;}
};

int main() {
    const Test t;
    cout<<t.getValue();
    return 0;
}
```

Output:
passing `const Test` as `this` argument of `int Test::getValue()` discards qualifiers

### *const Member Function Arguments*

A const member function cannot modify the values of data members of the calling object. However, it can alter the values of the data members of the objects passed by reference. Thus to prevent the member function from modifying the arguments passed to it by reference, the const qualifier can be used with member function arguments in both declaration and definition of the member function.

To understand the concept of const member function arguments, consider this example.

Example: A program to demonstrate const member function arguments

```cpp
#include<iostream.h>

class weight
{
int kilogram;
int gram;
public:

void getdata();

void putdata() const;
weight sum_weight(const weight&) const;
} ;

void weight::getdata()

{
cout<<"\n Kilograms:";
cin>>kilogram;
cout<<"Grams:";
cin>>gram;
}

void weight :: putdata () const
{
  cout<<"Kgs. and"<<gram<<" gros.\n";
}

weight weight::sum_weight(const weight& w2) const
{
  weight temp;

  temp.gram = gram + w2.gram;
  temp.kilogram = temp.gram/1000;
  temp.gram = temp.gram%1000;
  temp.kilogram += kilogram+w2.kilogram;
  return (temp) ;
}

int main ()
{
  weight w1,w2,w3;
  cout<<"Enter weight in kilograms and grams\n";
  cout<<"\n Enter weight #1" ;
  w1.getdata();
  cout<<"\n Enter weight #2" ;
  w2.getdata();
  w3=w1.sum_weight (w2);
  cout<<"\n Weight #1 = ";
  w1.putdata();
  cout<<"Weight #2 = ";
  w2.putdata();
  cout<<"Total Weight = ";
  w3.putdata();
  w3.sum_weight(w1,w2);
  return 0;
}
```

In this example, the function `sum_weight()` as well as the argument `w2` passed to it by reference are declared as const. Hence, if an attempt is made to alter any data of either `w1` (the calling object) or `w2` (object passed by reference), a compile-time error is generated.

## const Objects

Like member functions and member function arguments, the objects of a class can also be declared as const. An object declared as const cannot be modified and hence, can invoke only const member functions as these functions ensure not to modify the object. A const object can be created by prefixing the const keyword to the object declaration. Any attempt to change the data members of const objects results in a compile-time error.

The syntax for declaring a const object is

```
const class_name object_name;
```

Whenever an object is declared as const, it needs to be initialized at the time of declaration. However, the object initialization while declaring is possible only with the help of constructors.

![](img/a731e61117de9fb6458a81831effc8ca_203_0.png)

## TECHNIQUE 11

### INTEGER DATA TYPE (INT)

An integer is an integral whole number without a decimal point. These numbers are used for counting. For example 46, 167, -223 are valid integers. Normally an integer can hold numbers from -32768 to 32767. The int data type can further categorized into short, long and unsigned int.

The short int data type is used to store integer with a range of -32768 to 32767. However, if the need be a long integer (long int) can also be used to hold integers from -2,147,483,648 to 2,147,483,648. The unsigned int can have only positive integers and its range lies up to 65536.

- [ ] We already practice this technique
- [ ] This technique would not be suitable for our operation
- [ ] We practiced this in the past and need to jumpstart
- [ ] We should implement this technique

![](img/a731e61117de9fb6458a81831effc8ca_203_1.png)

## TECHNIQUE 12

### FLOATING POINT DATA TYPE (FLOAT)

A floating point number has a decimal point. Even if it has an integral value, it must include a decimal point at the end. These numbers are used for measuring quantities. Examples of valid floating point numbers are: 35.5, -66.3, and 49.07.

A float type data can be used to hold numbers from 3.4*10-38 to 3.4*10+38 with six or seven digits of precision. However, for more precision a double precision type (double) can be used to hold numbers from 1.7*10-308 to 1.7*10+308 with about 15 digits of precision.

- [ ] We already practice this technique
- [ ] This technique would not be suitable for our operation
- [ ] We practiced this in the past and need to jumpstart
- [ ] We should implement this technique

## TECHNIQUE 13

### VOID DATA TYPE

It is used for following purposes;

- It specifies the return type of a function when the function is not returning any value.
- It indicates an empty parameter list on a function when no arguments are passed.
- A void pointer can be assigned a pointer value of any basic data type.

- [ ] We already practice this technique
- [ ] This technique would not be suitable for our operation
- [ ] We practiced this in the past and need to jumpstart
- [ ] We should implement this technique

## SUMMARY

- The primary mechanism for hiding data is to put it in a class and make it private. Private data or functions can only be accessed from within the class. Public data or functions, on the other hand, are accessible from outside the class.
- Member functions are functions that are included within a class. (In some object-oriented languages, such as Smalltalk, member functions are called methods; some writers use this term in C++ as well.)
- In C++ programming, we store the variables in our computer's memory, but the computer has to know what kind of data we want to store in them. The amount of memory required to store a single number is not the same as required by a single letter or a large number. Further, interpretation of different data is different inside computer's memory.
- The Counter class has one data member: count, of type unsigned int (since the count is always positive). It has three member functions: the constructor Counter(), which we will look at in a moment; inc_count(), which adds 1 to count; and get_count(), which returns the current value of count.
- The initialization takes place following the member function declarator but before the function body. It is preceded by a colon.

## KNOWLEDGE CHECK

1. In C++, the declaration of functions and variables are collectively called ......
   a. class members
   b. function members
   c. object members
   d. member variables

2. The keywords private and public used in C++ are known as ............
   a. keyword labels
   b. visibility labels
   c. declaration labels
   d. display labels

3. The variables declared inside the class are known as data members and functions are known as ............
   a. data functions
