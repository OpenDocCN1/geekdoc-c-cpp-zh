Class StackInheritanceTest’s method main (Fig. 22.11) creates an object of class StackInheritanceTest called stack (lines 10–11). The program pushes integers onto the stack (lines 14, 16, 18 and 20). Autoboxing is used here to insert Integer objects into the data structure. Lines 28–33 pop the objects from the stack in an infinite while loop. If method pop is invoked on an empty stack, the method throws an EmptyListException. In this case, the program displays the exception’s stack trace, which shows the methods on the program-execution stack at the time the exception occurred. The program uses method print (inherited from List) to output the contents of the stack.

```
// Fig. 22.11: StackInheritanceTest.java
// Stack manipulation program.
import com.deitel.ch22.StackInheritance;
import com.deitel.ch22.EmptyListException;

public class StackInheritanceTest
{
   public static void main( String args[] )
   {
      StackInheritance< Integer > stack =
         new StackInheritance< Integer >();

      // use push method
      stack.push( -1 );
      stack.push( 0 );
      stack.push( 0 );
      stack.push( 1 );
      stack.push( 1 );
      stack.push( 3 );
      stack.push( 5 );
      stack.print();

      // remove items from stack
      try
      {
         int removedItem;

         while ( true )
         {
            removedItem = stack.pop(); // use pop method
            System.out.printf( "\n%d popped\n", removedItem );
            stack.print();
         } // end while
      } // end try

      catch ( EmptyListException emptyListException )
      {
         EmptyListException.printStackTrace();
      } // end catch
   } // end main
} // end class StackInheritanceTest
```