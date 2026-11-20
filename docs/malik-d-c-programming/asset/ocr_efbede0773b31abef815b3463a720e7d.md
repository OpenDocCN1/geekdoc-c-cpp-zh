and orderedLinkedList will provide separate definitions of the functions search, insertFirst, insertLast, and deleteNode and because these functions would access the instance variable, to provide direct access to the instance variables, the instance variables are declared as protected.

The definition of the class linkedListType includes a member function to overload the assignment operator. For classes that include pointer data members, the assignment operator must be explicitly overloaded (see Chapters 12 and 13). For the same reason, the definition of the class also includes a copy constructor.

Notice that the definition of the class linkedListType contains the member function copyList, which is declared as a private member. This is due to the fact that this function is used only to implement the copy constructor and overload the assignment operator.

Next, we write the definitions of the nonabstract functions of the class LinkedListClass.

The list is empty if first is nullptr. Therefore, the definition of the function isEmptyList to implement this operation is as follows:

```
```cpp
template <class Type>
bool linkedListType<Type>::isEmptyList() const
{
   return (first == nullptr);
}
```
```

# DEFAULT CONSTRUCTOR

The default constructor, linkedListType, is quite straightforward. It simply initializes the list to an empty state. Recall that when an object of the linkedListType type is declared and no value is passed, the default constructor is executed automatically.

```
```cpp
template <class Type>
linkedListType<Type>::linkedListType() //default constructor
{
   first = nullptr;
   last = nullptr;
   count = 0;
}
```
```

# DESTROY THE LIST

The function destroyList deallocates the memory occupied by each node. We traverse the list starting from the first node and deallocate the memory by calling the operator delete. We need a temporary pointer to deallocate the memory. Once the entire list is destroyed, we must set the pointers first and last to nullptr and count to 0.

```
```cpp
template <class Type>
void linkedListType<Type>::destroyList()
{
   nodeType<Type> *temp; //pointer to deallocate the memory
                          //occupied by the node
```
```