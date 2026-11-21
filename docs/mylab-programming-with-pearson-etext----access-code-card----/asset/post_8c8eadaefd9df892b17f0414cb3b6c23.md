
```cpp
case 4: // remove from end
   if ( ListObject.removeFromBack( value ) )
      cout << value << " removed from list\n";
   ListObject.print();
   break;
} // end switch
} while ( choice < 5 ); // end do...while

cout << "End list test\n\n";
} // end function testlist

int main()
{
   // test List of int values
   List< int > integerList;
   testList( integerList, "integer" );

   // test List of double values
   List< double > doubleList;
   testList( doubleList, "double" );
} // end main
```

Testing a List of integer values
Enter one of the following:
 1 to insert at beginning of list
 2 to insert at end of list
 3 to delete from beginning of list
 4 to delete from end of list
 5 to end list processing
? 1
Enter integer: 1
The list is: 1
? 1
Enter integer: 2
The list is: 2 1
? 2
Enter integer: 3
The list is: 2 1 3
? 2
Enter integer: 4
The list is: 2 1 3 4
? 3
2 removed from list
The list is: 1 3 4
? 3
1 removed from list
The list is: 3 4
? 4
4 removed from list
The list is: 3
? 4
3 removed from list
The list is empty
? 5
End list test
Testing a list of double values
Enter one of the following:
  1 to insert at beginning of list
  2 to insert at end of list
  3 to delete from beginning of list
  4 to delete from end of list
  5 to end list processing
? 1
Enter double: 1.1
The list is: 1.1
? 1
Enter double: 2.2
The list is: 2.2 1.1
? 2
Enter double: 3.3
The list is: 2.2 1.1 3.3
? 2
Enter double: 4.4
The list is: 2.2 1.1 3.3 4.4
? 3
2.2 removed from list
The list is: 1.1 3.3 4.4
? 3
1.1 removed from list
The list is: 3.3 4.4
? 4
4.4 removed from list
The list is: 3.3
? 4
3.3 removed from list
The list is empty
? 5
End list test
All nodes destroyed
All nodes destroyed

Fig. 19.3 | Manipulating a linked list. (Part 3 of 3)

## Class Template ListNode

Figure 19.3 uses class templates ListNode (Fig. 19.4) and List (Fig. 19.5). Encapsulated in each List object is a linked list of ListNode objects. Class template ListNode (Fig. 19.4) contains private members data and nextPtr (lines 27–28), a constructor (lines 16–20) to initialize these members and function getData (lines 22–25) to return the data in a node. Member data stores a value of type NODETYPE, the type parameter passed to the class template. Member nextPtr stores a pointer to the next ListNode object in the linked list. Line 13 of the ListNode class template definition declares class ListNode<NODETYPE> as a friend. This makes all member functions of a given specialization of class template List friends of the corresponding specialization of class ListNode, so they can access the private members of ListNode objects of that type. We do this for performance and because these two classes are tightly coupled—only class template List manipulates objects of class template ListNode. Because the ListNode class template parameter NODETYPE is used as the template argument for List in the friend declaration, ListNodes specialized with a particular type can be processed only by a List specialized with the same type (e.g., a List of int values manages ListNode objects that store int values). To use the type name ListNode<NODETYPE> in line 13, the compiler needs to know that class template List exists. Line 8 is a so-called forward declaration of class template List. A forward declaration tells the compiler that a type exists, even if it has not yet been defined.

> **Error-Prevention Tip 19.1**
> Assign nextPtr to the link member of a new node. Pointers must be initialized before they're used.

```cpp
// Fig. 19.4: ListNode.h
// ListNode class-template definition.
#ifndef LISTNODE_H
#define LISTNODE_H

// forward declaration of class List required to announce that class
// List exists so it can be used in the friend declaration at line 13
template< typename NODETYPE > class List;

template< typename NODETYPE >
class ListNode
{
friend class List< NODETYPE >; // make List a friend

public:
explicit ListNode( const NODETYPE &info ) // constructor
: data( info ), nextPtr( nullptr )
{
// empty body
} // end ListNode constructor

NODETYPE getData() const; // return data in node
{
return data;
} // end function getData

private:
NODETYPE data; // data
ListNode< NODETYPE > *nextPtr; // next node in list
}; // end class ListNode

#endif
```

Fig. 19.4 | ListNode class-template definition.

## Class Template List

Lines 148–149 of the List class template (Fig. 19.5) declare private data members firstPtr and lastPtr—pointers to the List’s first and last ListNodes. The default constructor (lines 14–18) initializes both pointers to nullptr. The destructor (lines 21–40) destroys all of the List’s ListNode objects when the List is destroyed. The primary List functions are insertAtFront (lines 43–54), insertAtBack (lines 57–68), removeFromFront (lines 71–88) and removeFromBack (lines 91–117). We discuss each of these after Fig. 19.5. Function isEmpty (lines 120–123) is called a predicate function—it does not alter the List; rather, it determines whether the List is empty. If so, true is returned; otherwise, false is returned. Function print (lines 126–145) displays the List’s contents. Utility function getNewNode (lines 152–155) returns a dynamically allocated ListNode object. This function is called from functions insertAtFront and insertAtBack.

```cpp
// Fig. 19.5: List.h
// List class-template definition.

#ifndef LIST_H
#define LIST_H


#include <iostream>
#include "ListNode.h" // ListNode class definition

template< typename NODETYPE >
class List
{
public:
// default constructor
   List()
   : firstPtr( nullptr ), lastPtr( nullptr )
   {
   } // empty body

   // end List constructor

   // destructor
   ~List()
   {
      if ( !isEmpty() ) // List is not empty
      {
         std::cout << "Destroying nodes ...\n";

         ListNode< NODETYPE > *currentPtr = firstPtr;
         ListNode< NODETYPE > *tempPtr = nullptr;

         while ( currentPtr != nullptr ) // delete remaining nodes
         {
            tempPtr = currentPtr;
            std::cout << tempPtr->data << " \n";
            currentPtr = currentPtr->nextPtr;
            delete tempPtr;
         } // end while
      } // end if

      std::cout << "All nodes destroyed\n\n";
   } // end List destructor
```

Fig. 19.5 | List class-template definition. (Part 1 of 4).

```cpp
std::cout << "All nodes destroyed\n\n";
} // end List destructor

// insert node at front of list
void insertAtFront( const NODETYPE &value )
{
   ListNode< NODETYPE > *newPtr = getNewNode( value ); // new node

   if ( isEmpty() ) // List is empty
      firstPtr = lastPtr = newPtr; // new list has only one node
   else // List is not empty
   {
      newPtr->nextPtr = firstPtr; // point new node to old 1st node
      firstPtr = newPtr; // aim firstPtr at new node
   } // end else
} // end function insertAtFront

// insert node at back of list
void insertAtBack( const NODETYPE &value )
{
   ListNode< NODETYPE > *newPtr = getNewNode( value ); // new node

   if ( isEmpty() ) // List is empty
      firstPtr = lastPtr = newPtr; // new list has only one node
   else // List is not empty
   {
      lastPtr->nextPtr = newPtr; // update previous last node
      lastPtr = newPtr; // new last node
   } // end else
} // end function insertAtBack

// delete node from front of list
bool removeFromFront( NODETYPE &value )
{
   if ( isEmpty() ) // List is empty
      return false; // delete unsuccessful
   else
   {
      ListNode< NODETYPE > *tempPtr = firstPtr; // hold item to delete

      if ( firstPtr == lastPtr ) // no nodes remain after removal
         firstPtr = lastPtr = nullptr;
      else
         firstPtr = firstPtr->nextPtr; // point to previous 2nd node

      value = tempPtr->data; // return data being removed
      delete tempPtr; // reclaim previous front node
      return true; // delete successful
   } // end else
} // end function removeFromFront
```

```cpp
// delete node from back of list
bool removeFromBack( NODETYPE &value )
{
   if ( isEmpty() ) // List is empty
      return false; // delete unsuccessful
   else
   {
      ListNode< NODETYPE > *tempPtr = lastPtr; // hold item to delete

      if ( firstPtr == lastPtr ) // List has one element
         firstPtr = lastPtr = nullptr; // no nodes remain after removal
      else
      {
         ListNode< NODETYPE > *currentPtr = firstPtr;

         // Locate second-to-last element
         while ( currentPtr->nextPtr != lastPtr ) // move to next node
            currentPtr = currentPtr->nextPtr; // move to next node

         lastPtr = currentPtr; // remove last node
         currentPtr->nextPtr = nullptr; // this is now the last node
      } // end else

      value = tempPtr->data; // return value from old last node
      delete tempPtr; // reclaim former last node
      return true; // delete successful
   } // end else
} // end function removeFromBack

// is List empty?
bool isEmpty() const
{
   return firstPtr == nullptr;
} // end function isEmpty

// display contents of List
void print() const
{
   if ( isEmpty() ) // List is empty
   {
      std::cout << "The list is empty\n\n";
      return;
   } // end if

   ListNode< NODETYPE > *currentPtr = firstPtr;

   std::cout << "The list is: ";

   while ( currentPtr != nullptr ) // get element data
   {
      std::cout << currentPtr->data << ' ';
      currentPtr = currentPtr->nextPtr;
   } // end while
}
```
