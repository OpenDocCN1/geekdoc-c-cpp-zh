# Class Template List

Lines 148–149 of the List class template (Fig. 19.5) declare private data members firstPtr and lastPtr—pointers to the List’s first and last ListNodes. The default constructor (lines 14–18) initializes both pointers to nullPtr. The destructor (lines 21–40) destroys all of the List’s ListNode objects when the List is destroyed. The primary List functions are insertAtFront (lines 43–54), insertAtBack (lines 57–68), removeFromFront (lines 71–88) and removeFromBack (lines 91–117). We discuss each of these after Fig. 19.5. Function isEmpty (lines 120–123) is called a predicate function—it does not alter the List; rather, it determines whether the List is empty. If so, true is returned; otherwise, false is returned. Function print (lines 126–145) displays the List’s contents. Utility function getNewNode (lines 152–155) returns a dynamically allocated ListNode object. This function is called from functions insertAtFront and insertAtBack.

```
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
   } // end destructor
```

Fig. 19.5 | List class-template definition. (Part 1 of 4).