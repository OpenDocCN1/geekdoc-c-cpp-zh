# Value of data member in A object is 6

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