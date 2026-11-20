```
if ( isEmpty() )
{
System.out.printf( "Empty %s\n", name );
return;
} // end if
System.out.printf( "The %s is: ", name );
ListNode< T > current = firstNode;
// while not at end of list, output current node's data
while ( current != null )
{
System.out.printf( "%s ", current.data );
current = current.nextNode;
} // end while
System.out.printIn( "\n" );
} // end method print
} // end class List< T >
```

# Fig. 22.3 | ListNode and List class declarations. (Part 4 of 4).

```
// Fig. 22.4: EmptyListException.java
// Class EmptyListException declaration.
package com.deitel.ch22;
public class EmptyListException extends RuntimeException
{
// no-argument constructor
public EmptyListException()
{
this( "List" ); // call other EmptyListException constructor
} // end EmptyListException no-argument constructor
// one-argument constructor
public EmptyListException( String name )
{
super( name + " is empty" ); // call superclass constructor
} // end EmptyListException one-argument constructor
} // end class EmptyListException
```

# Fig. 22.4 | EmptyListException class declaration.

```
// Fig. 22.5: ListTest.java
// ListTest class to demonstrate List capabilities.
import com.deitel.ch22.List;
import com.deitel.ch22.EmptyListException;
public class ListTest
{
```

# Fig. 22.5 | ListTest class to demonstrate List capabilities. (Part 1 of 2).