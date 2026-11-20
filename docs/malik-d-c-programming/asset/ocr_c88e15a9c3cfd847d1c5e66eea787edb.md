Recall that in the linear representation of a stack, the value of stackTop indicates the number of elements in the stack, and the value of stackTop - 1 points to the top item in the stack. With the help of stackTop, we can do several things: find the top element, check whether the stack is empty, and so on.

Similar to the linear representation, in a linked representation, stackTop is used to locate the top element in the stack. However, there is a slight difference. In the former case, stackTop gives the index of the array. In the latter case, stackTop gives the address (memory location) of the top element of the stack.

The following class implements the functions of the abstract class stackADT:

```
//Definition of the node
template <class Type>
struct nodeType
{
   Type info;
   nodeType<Type> *link;
};
```

```
template <class Type>
class linkedStackType: public stackADT<Type>
{
public:
   const linkedStackType<Type>& operator=
      (const linkedStackType<Type>&);
   //Overload the assignment operator.
```

```
bool isEmptyStack() const;
//Function to determine whether the stack is empty.
//Postcondition: Returns true if the stack is empty;
//               otherwise returns false.
```

```
bool isFullStack() const;
//Function to determine whether the stack is full.
//Postcondition: Returns false.
```

```
void initializeStack();
//Function to initialize the stack to an empty state.
//Postcondition: The stack elements are removed;
//               stackTop = nullptr;
```

```
void push(const Type& newItem);
//Function to add newItem to the stack.
//Precondition: The stack exists and is not full.
//Postcondition: The stack is changed and newItem
//               is added to the top of the stack.
```