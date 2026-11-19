
constructor and linked to the `buffer` pointer in `Q1`, as shown in Figure 3.5. When `Q1` goes out of scope, `Q1` is returned to the stack. Now what happens to the heap object (integer array) linked to `Q1`? If `Q1` is simply deallocated, the object from the heap will hang up and can never be accessed or garbage-collected. To avoid this situation, the C++ runtime system will call the destructor whenever a function exits, to delete any objects that are created in a constructor and are linked to an object that is going out of scope.

In the `foo()` function in the example above, we also created a heap object and linked it to `Q2`. Since this object is not created in a constructor, we must call the `delete` operation outside the destructor to delete the object. We call the delete operation before exiting the `foo()` function. When the object linked to `Q2` is deallocated, what happens to the heap object (integer array) linked to the object, as shown in Figure 3.6? Again, to garbage-collect the heap object created in the constructor, the `delete` operation will call the destructor to delete any objects that are created in a constructor and are linked to an object that is being deleted.

In summary, the destructor will be called in the following situations:

- 1. When a function exits and a local object (from stack) goes out of scope. The destructor will be called to garbage-collect any objects linked to the local object before the memory of the local object goes out of scope.
- 2. When a program (the `main` function) ends and global or static objects exist. Since the `main` function is treated like any other functions, the destructor will be called. However, when the `main` function exits, the entire program exits, the OS will take back the entire memory segment allocated to the program.
- 3. When the `delete` function is called. An object allocated using the `new` operator (from heap) outside the class must be explicitly deallocated using the `delete` operator. The destructor will be called to garbage-collect any objects linked to the object to be deleted.
- 4. When the destructor is explicitly called. The destructor is simply a function. A user can call the destructor function like calling any other functions.

Furthermore, to garbage-collect the memory in a collection of objects, we need to delete each object through an iteration structure. For example, to delete a linked list of object, one cannot simply set the head pointer to null or delete the head only. Below is an example of deleting a linked list using a while loop, which delete the objects one by one from the head to the tail.

```
temp = head;
while (temp != null) {
    temp = temp->next;
    delete head;
    head = temp;
}
```

One can also use a recursive procedure to delete the objects backward from the tail to the head, as shown in the code below:

```
void deleteList(ListNode *p) {
    if (p == null)
        return;
    else {
        deleteList(p->next); // size-(n-1) problem
        delete p;
    }
}
```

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

![](img/2d62ff58ee858b9744f03ead2bbceaf2_176_0.png)

## 3.3.5 Memory leak detection

To make sure that your program does not have a memory leak, you should create a memory allocation and deallocation table that lists all the malloc (new) calls and the corresponding free (delete) calls that garbage-collect the memory created by the malloc (new) calls.

Tools have been developed to detect memory leak. Visual Studio has a built-in tool to detect possible leak. To use the tool, you will need to define the flag to map malloc calls to C Run-Time (CRT) debugger and to include necessary library functions.

We will use the following program to demonstrate memory leak detection in Visual Studio. The program is the C++ version of the case study discussed in Chapter 2, Section 2.10.

```
#include <iostream>
#include <string>
#include <stdlib.h> // include memory leak detection library functions
#include <crtdbg.h> // include memory leak detection library functions
#pragma warning(disable: 4996) // comment out if not in Visual Studio
using namespace std;
/********************************************************************* Macros *********************************************************************/
#define _CRTDBG_MAP_ALLOC // Define flag to map malloc calls to debugger
#define ARRAY_SIZE 32
/********************************************************************* Forward Declarations *********************************************************************/
class container;
class person;
void branching(char c, container** pointerToHead); // given
char* get_name();
void printFirst(container* root);
int insertion(container** pointerToHead);
person* search(container* root, char* sname);
void deleteFirst(container** pointerToHead);
void deleteAll(container** pointerToHead);
void printAll(container* root);
/********************************************************************* Class Definitions *********************************************************************/
// A class to hold attributes of a person
class person{
public:
char *name; // a pointer to string. No memory for the string
char *email; // a pointer to string. No memory for the string
int phone;
person() { // Default constructor.
name = NULL;
email = NULL;
phone = 0;
};
// Constructor WITH parameters to initialize the class properties
person(char *cName, char *cEmail, int iPhone) {
name = new char[ARRAY_SIZE]; // acquiring memory for storing
email = new char[ARRAY_SIZE]; // acquiring memory for storing
strcpy(name, cName); // initialize name
strcpy(email, cEmail); // initialize email
phone = iPhone; // initialize phone
};
virtual ~person() { // Destructor: Deallocate all heap memory.
delete name;
delete email;
};
};

class container { // A class for nodes of the linked list.
public:
person *plink; // points to a person object
container *next;
container() { // Default Constructor
plink = NULL;
next = NULL;
};
// Constructor initializing plink and next.
container(person *p, container *n) {
plink = p;
next = n;
};
};

int main() { // Entry point of the program.
container* head = NULL; // Declare head as a local variable of main
// Print a menu for selection
char ch = 'i';
do {
std::cout << "Enter your selection" << endl;
std::cout << "\t:i: insert a new entry" << endl;
std::cout << "\t:d: delete one entry" << endl;
std::cout << "\t:r: delete all entries" << endl;
std::cout << "\t:s: search an entry" << endl;
std::cout << "\t:p: print all entries" << endl;
std::cout << "\t:q: quit" << endl;
std::cin >> ch;
ch = tolower(ch); // Convert any uppercase char to lowercase.
branching(ch, &head); // passing pointer to head pointer
std::cout << endl;
} while (ch != 'q');
```
