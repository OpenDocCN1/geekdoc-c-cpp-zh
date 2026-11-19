
objects which allocate and deallocate Heap memory. (See Chapter 17, "Classes That Use Null-Terminated Character Strings.") A much more concise example of a destructor is shown in section 12.4, in which a destructor of the class FirstClass reduces the count of active objects of a class when an object of the class is being destroyed.

## 12.4 Accessing an Object of a class Using the Pointer-to-Member (->) Operator

The Pointer-to-Member operator allows us to access the visible data members and methods of an object of a class by using the address of the object. For this purpose, we define a pointer to an object as a variable in the same way that we define a pointer to char or a pointer to any one of the other basic variable types. The name of the class is followed by the * operator, which is followed by the variable name of the pointer. As an example, consider the declaration below of the pointer variable APointer, which is defined as a pointer to an object of the class FirstClass.

```
FirstClass* APointer;
```

If necessary, the size of a pointer variable field on your system may be determined by using the sizeof operator in a program where the field is declared. For example, the following cout << statement can be used to display the size in bytes of the APointer field.

```
cout << " Size of APointer field in bytes is "
<< sizeof(FirstClass*) << endl;
```

Once the pointer variable is defined it may be used to access the methods of an object, as well as its data members where they are visible. This has to be done in two steps. First, the reference to the A object is assigned to the APointer variable.

```
APointer = &A;
```

This step is done once prior to attempting to access the object using the pointer field.

Second, the Pointer-to-Member (->) operator is used to access the methods of the referenced object. For example to update the nr data member of the FirstClass object A to a value of 6, we access the putNr method as follows.

```
APointer -> putNr (6);
```

The entire program at the end of the previous section can be rewritten as follows to illustrate the use of the Pointer-to-Member operator.

```
#include <iostream>
#include <cstdlib>
using namespace std;

class FirstClass {
    public:
        void putNr (int x) { nr = x; }
        int getNr () { return nr; }

    private:
        int nr;
};

int main() {
    FirstClass A;
    FirstClass* APointer;
    APointer = &A;
    APointer -> putNr (6);
    cout << "Value of data member in A object is "
         << APointer -> getNr() << endl;
    return EXIT_SUCCESS;
}
```

The output from running this program appears below.

Value of data member in A object is 6

The approach of using the Pointer-to-Member operator to access the visible methods and the data members of objects of a class is even more helpful when accessing the contents of objects which are dynamically allocated in Heap memory. In fact, the usage of pointers to access objects on the Heap is the only way to access such data, and of the various methods of pointer access which are available in C++, the Pointer-to-Member operator is the one that is primarily used for this purpose. The following program illustrates the usage of the new operator to acquire Heap memory for an object of the class FirstClass and to assign its address to a pointer variable. Thereafter, the methods of the object are accessed using the Pointer-to-Member operator to update and to retrieve the data of the object's data member nr.

```
#include <iostream>
#include <cstdlib>
using namespace std;

class FirstClass {
    public:
        void putNr( int x ) { nr = x; }
        int getNr ( ) { return nr; }
    private:
        int nr;
};

int main( ) {
    FirstClass* APointer;
    if (APointer = new FirstClass) {
        APointer -> putNr( 7);
        cout << "Value of data member in new object is "
             << APointer -> getNr() << endl;
    }
    else
        cout << "No Heap memory available." << endl;
    return EXIT_SUCCESS;
}
```

Likewise, the output from running this program appears below.

Value of data member in new object is 7

The Pointer-to-Member operator can also be used within methods of a class, as long as a pointer to an object is available within those methods.

## 12.5 Introducing the this Pointer

There is a specialized pointer that is available for all methods of a class, which is known as this. When a method is called on behalf of an object, this refers to that object. In order to visualize this for objects of the FirstClass, the two methods of the class, getNr and putNr, may be rewritten as shown below. Then, these methods may be called as shown in the full program example in section 12.2 above, and the execution of the program will be the same.

```
#include <iostream>
#include <cstdlib>
using namespace std;

class FirstClass {
public:
    void putNr (int x) { this -> nr = x; }
    int getNr () { return this -> nr; }
private:
    int nr;
};

int main() {
    FirstClass A;
    A.putNr (6);
    cout << "Value of data member in A object is "
         << A.getNr() << endl;
    return EXIT_SUCCESS;
}
```

Be aware that this is a reference to the target object in the calling function or method. The this pointer does not produce the contents of that object. The this pointer only provides the location of the object in the memory space of the calling program. If the method needs to work directly with the contents of the target object as a whole, it should refer to that object by using the expression *this. Note that the program above uses the dot (.) operator to join the target object with its method calls.

At this point, the enhanced syntax may appear to add nothing to the discussion. However, circumstances will arise later in which the use of the this reference provides to the caller the only viable access to a referenced object.

The version of the program below uses the Pointer-to-Member operator in the main calling code, as does the example program in Section 12.4 above.

```
#include <iostream>
#include <cstdlib>
using namespace std;

class FirstClass {
    public:
    void putNr (int x) { this -> nr = x; }
    int getNr () { return this -> nr; }

    private:
    int nr;
};

int main() {
    FirstClass* APointer;
    APointer = new FirstClass;
    APointer -> putNr (6);
    cout << "Value of data member in A object is "
         << APointer -> getNr() << endl;
    return EXIT_SUCCESS;
}
```

In this example, the target object of the this reference is the object that is pointed to by the reference variable APointer. That object, which resides in Heap space, is accessed by both method calls putNr and getNr.

Note that the Pointer-to-Member operator is a replacement for three operators that may be used to specify this kind of referencing in an address expression. These operators are round parentheses (), asterisk *, and dot (.). The example below shows that the -> operator in the expression APointer -> getNr() replaces those three operators in the expression (*APointer) . getNr(). The sequence of three operators is not difficult to use with only one Pointer-to-Member operation. However, it can become quite cumbersome when an expression requires more than one such operation. Accordingly, the use of the Pointer-to-Member operator is highly recommended.

## 12.6 Example Use of class: A Program to Accumulate a Sum

In the interest of providing the student the opportunity to explore more fully the elementary usages of the class syntax, the following example program solves the problem of accumulating the running sum of a list of input numbers and providing the running average of those numbers.

Problem analysis shows that two variables are initially required: (1) an accumulator for the running sum, and (2) an average to be displayed. These two variables will have data type double to allow decimal numbers with fractional parts. A third variable becomes evident during the analysis of the procedure to calculate the running average. This is the
