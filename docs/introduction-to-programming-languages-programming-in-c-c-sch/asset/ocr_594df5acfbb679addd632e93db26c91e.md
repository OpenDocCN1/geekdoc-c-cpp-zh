How do we delete an array of objects? We can use a loop to delete each element, just like we did in the examples above.

However, the language provides a library function to delete all the elements one by one without the user to explicitly use a loop. The operation is delete[] p; where p is pointing to an array of objects or structures. The code below shows an example of using delete[] p operation:

```
#include <iostream>
using namespace std;
#define size 4
class arrayObject {
public:
    int x; double y;
    arrayObject() { // constructor showing it is called by printing
        cout << "arrayObject's constructor called" << endl;
    }
    ~arrayObject() { // destructor showing it is called by printing
        cout << "arrayObject's destructor called" << endl;
    }
};
void main() {
    arrayObject *p, *q; // declare two pointer variables to the object
    p = new arrayObject[size]; // Create an array of objects
    for (q = p; q < p + size; q++) { // Initialize the objects
        q->x = 10;
        q->y = 1.5;
    }
    for (q = p; q < p + size; q++) {
        cout << "Element address " << q << " Element x value: " << q->x << endl;
        cout << "Element address " << q << " Element y value: " << q->y << endl;
    } delete[] p;
}
```

The output of the program shows that the destructor is called four times (size of the array), because the delete operation is called four times automatically to delete each element of the array.

![](bbox=[0.29, 0.71, 0.66, 0.89])