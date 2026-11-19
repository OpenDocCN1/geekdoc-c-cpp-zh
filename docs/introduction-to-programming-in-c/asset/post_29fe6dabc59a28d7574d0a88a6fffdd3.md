
object D using the putDept overload constructor of the Employee class. This last statement implements the composition.

```
int main ( )
{int a =12345, b = 67, c = 89;
Department A; // Referenced object
A.putCode (b);
Employee D (a, &A); // Referencing object binds the Composition
```

Composition makes available a relationship at the program’s compile time and implements this relationship at the program’s run time. Consequently, this relationship may be updated at run time as well. This is shown below. In these three lines of code, a new Department object C is instantiated and its data member populated. Then, the Employee object D is provided with the reference (i.e., a pointer) to object C.

```
Department C; // new Referenced object
C.putCode (c);
D.putDept (&C); // Bind the composition
```

A sample program that demonstrates this composition, including retrieval access, appears below.

```
#include <iostream>
using namespace std;
#include <cstdlib>

class Department {
private:
int deptcode;
public:
void putCode (int x) { deptcode = x ; }
int getCode ( ) { return deptcode; }
};

class Employee {
private:
int idno;
Department* deptPtr;
Employee () { idno = 0; deptPtr = NULL; }

public:
Employee ( int id, Department* D)
{ idno = id;
  deptPtr = D;
}

void putIdno ( int y ) { idno = y; }
int getIdno ( ) { return idno; }
void putDept ( Department* a ) { deptPtr = a; }
Department* getDept ( ) { return deptPtr; }
int showDept ( ) { return deptPtr->getCode(); }
};
```

```
int main () {
  int a = 12345, b = 67, c = 89;
  Department A; // Referenced object
  A.putCode (b);
  cout << "For Dept A, code = " << A.getCode () << endl;
  Employee D; // Referencing object
  D.putIdno (a);
  D.putDept (&A);
  cout << "For Employee " << D.getIdno() << " the Dept is "
       << D.showDept() << endl;
  Department C; // new Referenced object
  C.putCode (c);
  cout << "For Dept object C, id = " << C.getCode () << endl;
  D.putDept (&C);
  cout << "For Employee " << D.getIdno() << " the Dept is now "
       << D.showDept() << endl;
  cout << "Program terminating" << endl;
  return EXIT_SUCCESS;
}
```

The results of executing this program are shown below.

```
For Dept A, code = 67
For Employee 12345 the Dept is 67
For Dept object C, id = 89
For Employee 12345 the Dept is now 89
Program terminating
```

## 15.2 A Small Linked-List Example of Composition

The previous example demonstrated composition between two objects of different classes. Composition may also be used when one object of a class points to another object of the same class, or if a defined pointer field points to the first of a list of objects in a class. The latter case is commonly referred to by the name Linked List. A very small example program demonstrating such a list, which is assigned only one member node, is given below. Each entry in a linked list is commonly called a Node.

In this example, a Node class is defined. This class contains two data members: one to contain a single character and the other to contain a pointer to a next Node. Three methods are defined for this class: (1) a default constructor, which creates the placeholder Node used by the caller, (2) a method called putOneNode, which creates a single list element in dynamic Heap memory, and (3) another method called getChar, which retrieves the character data from that element. You will notice that the getChar method returns the value in the data member x to the calling program.

```
class Node {
private:
    char x;
    Node* nextPtr;
public:
    Node() {};
    Node* putOneNode (Node*, char);
    char getChar() { return x; }
};
```

In the full method implementations below, the **putOneNode** method uses the **new** operator to allocate dynamic Heap memory for a **Node** and it tests if the memory for the **Node** was allocated, i.e., the address of the allocated Heap memory has been assigned to the temporary pointer variable **temp**, which is declared within the scope of the method. Thereafter, the method moves the parameter value to the data member **x** and initializes the **nextPtr** field to **NULL**. Finally, the method returns to the caller the value of the pointer to the acquired Heap memory. The caller is then responsible for managing the pointer. At the point of the return statement in the **putOneNode** method, the pointer variable **temp** points to a fully constituted object of the class **Node**, which resides in the Heap memory. A copy of the value in the pointer variable **temp** is returned to the caller, i.e., the **main**, where it is assigned to the variable **ptrToNode**, which has also been defined as a pointer to **Node**.

```
Node* Node::putOneNode (Node* y, char z) {
    Node* temp = NULL;
    if (temp == new Node)
    {
        {temp->x = z;
        temp->nextPtr = y; }
    }
    return temp;
}
```

We observe in the **main** of this program that both a pointer-to-Node (Node*) and a **Node** are defined. The pointer-to-Node (ptrToNode) is the focus of the action in this little piece of code, as it illustrates this second usage of composition. This pointer variable is the assignee of the invocation of the **putOneNode** method, and it is used as the reference to the **getChar** method by using the Pointer-to-Member (->)operator. On the other hand, the sole purpose of the **Node** a is to serve as a placeholder so that the initial invocation can be done to the **putOneNode** method to create the first member of the linked list. The second usage of the putOneNode method creates the second member of the linked list. You will observe that the second member of the linked list is inserted at the head of the list prior to the first member. Note that none of the data members of Node a are used in this program for any purpose.

```
int main( ) {
    Node* ptrToNode = NULL;
    Node a; // placeholder Node
    ptrToNode = a.putOneNode (ptrToNode, 'A');
    cout << "Character in Node is " << ptrToNode->getChar( )
         << endl;
    ptrToNode = a.putOneNode (ptrToNode, 'B');
    cout << "Character in Node is " << ptrToNode->getChar( )
         << endl;
    return EXIT_SUCCESS;
}
```

If we wish to view the contents of the linked list, we can write another method that will pass through the list and will display the user data that is contained in each of the elements of the list. The return-type of the method will be void because no status or other information needs to be passed back to the calling program. The name of the method will be displayList, and it will receive one parameter, which will be a pointer to the top of the list. The method will display the user data that is contained in an element of the list, and then will use the next pointer in that element to advance to the next element. When the next pointer of an element contains the value NULL, the method will terminate its display. The source code for this method is shown below.

```
void Node::displayList (Node* ptr)
{Node* temp;
    for (temp = ptr; temp != NULL; temp = temp -> nextPtr)
        cout << "User data value is " << temp -> x << endl;
}
```

This method is called in the program using the following statement immediately prior to the return statement.

```
a.displayList (ptrToNode);
```

The resulting output from this code will be

User data value is B
User data value is A

You will notice that the user data values are in the reverse order from which they were entered into the elements of the list. This is because the putOneNode method inserts each new element at the front of the list. The full program for this example of Composition is listed below.

```
#include <iostream>
using namespace std;
#include <cstdlib>
#include <cstring>
class Node
{
private:
   char x;
   Node* nextPtr;
public:
   Node ( ) {}
   Node* putOneNode (Node*, char);
   char getChar ( );
   void displayList (const Node*);
};
Node* Node::putOneNode (Node* y, char z) {
   Node* temp = NULL;
   if (temp == new Node)
   {
   {temp->x = z;
   temp->nextPtr = y; }
   return temp;
   }
}
char Node::getChar ( ) {
   return x;
}
void Node::displayList (const Node* ptr) {
```
