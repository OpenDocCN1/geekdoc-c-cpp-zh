
- 5. Enhance your program for Problem 2 to compare the objects A and B to see if they are equal at several points in the execution of the program after the two objects have been instantiated, and to display the result of each comparison.

## Using friend Functions and classes

One thing that has allowed C++ to flourish as an Object-Oriented language is its flexibility. One piece of C++ syntax which provides flexibility to the programmer is the friend keyword. The friend keyword applies both to functions and to classes, and it is the topic of this chapter. The specific area in which friend provides flexibility is that of communication among objects of various classes or of communication of objects with their invoking program environments when the design of an application has failed to provide that communication. This flexibility is provided by friend at two levels, which are the friend function and the friend class. The friend function and the friend class will be discussed in the two sections below in this chapter.

Lack of flexibility, i.e. rigidity or strictness, has caused the lack of popularity of such a structured language as Pascal, and such Object-Oriented languages as smalltalk and simula. These languages have insisted on strict adherence to the design concepts on which they are based. Pascal required strict adherence to data types, thereby tying the hands of the programmer. Smalltalk and simula required strict adherence to the implementation of the Object-Oriented design concepts that were promulgated by the gurus of Object-Oriented design, thereby tying the hands of the application designers.

If an Object-Oriented program design were found to contain a flaw or an omission, the smalltalk programmer would have to redesign the application before proceeding with the program. If the project were under a serious time schedule constraint, a requirement for a major redesign could seriously jeopardize the viability of the project. Accordingly, very strict languages such as smalltalk and simula lost popularity.

The purpose of the friend keyword is to provide flexibility after the fact of an Object-Oriented object-oriented design containing a flaw or omission. Accordingly, new Object-Oriented software programs in C++ should not be initially designed to require the use of friend.

### 14.1 The friend Function

Primarily, the friend function facilitates interaction between an object of a class and its invoking program environment. However, there are circumstances where a friend function can facilitate the communication among objects of the same class or of different classes.

The example below illustrates a situation in which friend facilitates the interaction between an object and its invoking code. A small class has been designed so that one of its objects will add and count integer numbers which are input to it and also report their sum. The code which defines this class is shown below.

```
class AddInt {
    public:
    AddInt() { sum = ct = 0; }
    void putInt ( int x ) { sum += x; ++ct; }
    int retrieveSum ( ) { return sum; }
    private:
    int sum, ct;
};
```

This class definition is then introduced to a company's source code library in the file AddInt.h, where it is cast in concrete, and it will just about take an act of Congress to make major revisions to it. (Yes, professional programming establishments do work this way.)

The following program uses the AddInt class to maintain the running sum of a list of input integers and to report that sum to the invoking program on an ongoing basis.

```
#include <iostream>
using namespace std;
#include <cstdlib>

#include "Code_Library:AddInt.h"

int main ()
{int ino; AddInt A;
cout << "Enter a list of integers, hitting <Enter> after each."
<< endl;
cout << " Enter control-Z at the end of the list." << endl;
while (cin >> ino, (!cin.eof()) && cin.good()))
{ A.putInt (ino);
cout << "Running sum = " << A.retrieveSum () << endl;
}
if (!cin.eof())
cout << "Invalid input" << endl;
cout << " Program terminating" << endl;
return EXIT_SUCCESS;
}
```

This invoking code does the specified task. However, the user approaches the programmer at a time late in the project development and asks that in addition to the running sum, the running count of entries and the running average be displayed alongside. This is not very good because the manager of the source code library will not allow us to make a major change to the class definition, even though we argue that we need to supply only a single method that provides the count to the invoking code.

However, the manager will allow us to update the source definition of the AddInt class with a friend function because the specification of the friend function is not a major enhancement to the class. (The definition of the word major in this context is outside the scope of this book.) The enhancement to the class definition provides only a prototype definition of the friend function, and then it expects that the program will provide the full definition later.

In order to fulfill the user's new request, we need to add a method to the AddInt class, which retrieves the count of integer entries that have been added into the running sum.

Such a method could be written as follows:

```
int retrieveCount() { return ct; }
```

The code in this method is very simple, but we have been told that only a friend function is acceptable. So to add the friend function to the application, we insert its prototype declaration into the definition of the AddInt class at the beginning of the class, prior to the specification of its public and private areas. Accordingly, the definition of the friend function occurs in an area of the class definition that is public by default. The updated definition of the class appears as follows.

```
class AddInt {
    friend int retrieveCount (AddInt&);
    public:
        AddInt() { sum = ct = 0; }
        void putInt ( int x ) { sum += x; ++ct; }
        int retrieveSum ( ) { return sum; }
    private:
        int sum, ct;
};
```

We see that the prototype of the function is prefaced by the keyword **friend**. Also, it contains a parameter that is a reference to an object of the **AddInt** class. Because the **friend** function is not a method of that class, it needs to have immediate access to a reference to an object of the class. This parameter allows the **friend** function to access the data members of the class directly within the scope of its own code. Without the **friend** syntax, this access would not be allowed.

Subsequently, when the program code is written for the **friend** function **retrieveCount()**, a parameter name will be supplied for the referenced object and the function will use that name in association with the dot (.) operator to access the **ct** data member of the **AddInt** class directly. The full function definition of the **retrieveCount()** function appears below.

```
int retrieveCount (AddInt& Z) { return Z.ct; }
```

This function definition is included with the full definitions of the methods of this class. We observe that the full definition of the **friend** function does not include the `::` class scope operator. Accordingly, the reference parameter to an object of the class is required in order to specify the association of the function with the class.

When the **friend** function is called in the program's **main()**, the syntax used for the call is that of a regular function call, as opposed to a method call. The name of the function is given first, followed by the parameter list, in which the name of the object is provided as a parameter. As you can see in the code below, the **friend** function **retrieveCount ()** is called twice in the program's main function. It is called first to produce the running count and second to calculate the running quotient.

```
int main ()
{
int ino; AddInt A;
cout << "Enter a list of integers, hitting <Enter> after each." << endl;
cout << "Enter control-Z at the end of the list." << endl;
while (cin >> ino, (!cin.eof() && cin.good()))
{
A.putInt (ino);
cout << "Running sum = " << A.retrieveSum () << endl;
cout << "Running Count = " << retrieveCount(A) << endl;
cout << "Running Average = "
<< (double) A.retrieveSum () / retrieveCount(A) << endl;
}
if (!cin.eof())
cout << "Invalid input" << endl;
cout << "Program terminating" << endl;
return EXIT_SUCCESS;
}
```

The following output is received when the program is executed.

```
Enter a list of integers, hitting <Enter> after each.
Enter control-Z at the end of the list.
12
Running sum = 12
Running Count = 1
Running Average = 12
23
Running sum = 35
Running Count = 2
Running Average = 17.5
^Z
^Z
Program terminating
```

### 14.2 The friend class

The primary purpose of a friend class is to provide access to a feature of another class to an invoking program without which the program would not have access to that feature.
