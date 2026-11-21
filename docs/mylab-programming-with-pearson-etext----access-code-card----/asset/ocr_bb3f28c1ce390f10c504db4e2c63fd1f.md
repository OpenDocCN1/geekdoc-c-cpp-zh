```
public:
// push calls the List function insertAtFront
void push( const STACKTYPE &data )
{
   insertAtFront( data ); // insert at front of stack
} // end function push

// pop calls the List function removeFromFront
bool pop( STACKTYPE &data )
{
   return removeFromFront( data );
} // end function pop

// isStackEmpty calls the List function isEmpty
bool isStackEmpty() const
{
   return this->isEmpty();
} // end function isStackEmpty

// print calls the List function print
void printStack() const
{
   this->print(); // print stack
} // end function print

}; // end class Stack

#endif
```

# Fig. 19.13 | Stack class-template definition. (Part 2 of 2)

# Dependent Names in Class Templates

The explicit use of this on lines 27 and 33 is required so the compiler can properly resolve identifiers in template definitions. A dependent name is an identifier that depends on a template parameter. For example, the call to removeFromFront (line 21) depends on the argument data which has a type that’s dependent on the template parameter STACKTYPE. Resolution of dependent names occurs when the template is instantiated. In contrast, the identifier for a function that takes no arguments like isEmpty or print in the List superclass is a non-dependent name. Such identifiers are normally resolved at the point where the template is defined. If the template does not yet exist instantiated, then the code for the function with the non-dependent name does not yet exist and some compilers will generate compilation errors. Adding the explicit use of this-> in lines 27 and 33 makes the calls to the base class’s member functions dependent on the template parameter and ensures that the code will compile properly.

# Testing the Class Class Template

The stack class template is used in main (Fig. 19.14) to instantiate integer stack intStack of type Stack< int > (line 9). Integers 0 through 2 are pushed onto intStack (lines 14–18), then popped off intStack (lines 23–28). The program uses the Stack class template to create doubleStack of type Stack< double > (line 30). Values 1.1, 2.2 and 3.3 are pushed onto doubleStack (lines 36–41), then popped off doubleStack (lines 46–51).