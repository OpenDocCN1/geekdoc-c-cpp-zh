```
// remove first node from List
public T removeFromFront() throws EmptyListException
{
   if ( isEmpty() ) // throw exception if List is empty
      throw new EmptyListException( name );

   T removedItem = firstNode.data; // retrieve data being removed

   // update references firstNode and lastNode
   if ( firstNode == lastNode )
      firstNode = lastNode = null;
   else
      firstNode = firstNode.nextNode;

   return removedItem; // return removed node data
} // end method removeFromFront

// remove last node from List
public T removeFromBack() throws EmptyListException
{
   if ( isEmpty() ) // throw exception if List is empty
      throw new EmptyListException( name );

   T removedItem = lastNode.data; // retrieve data being removed

   // update references firstNode and lastNode
   if ( firstNode == lastNode )
      firstNode = lastNode = null;
   else // locate new lastNode
   {
      ListNode< T > current = firstNode;

      // loop while current node does not refer to lastNode
      while ( current.nextNode != lastNode )
         current = current.nextNode;

      lastNode = current; // current is new lastNode
      current.nextNode = null;
   } // end else

   return removedItem; // return removed node data
} // end method removeFromBack

// determine whether list is empty
public boolean isEmpty()
{
   return firstNode == null; // return true if List is empty
} // end method isEmpty

// output list contents
public void print()
{

```