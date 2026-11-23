# DISPLAY 13.17 Interface File for a Stack Class (part 2 of 2)

```
22     void push(char the_symbol);
23     //Postcondition: the_symbol has been added to the stack.
24
25     char pop( );
26     //Precondition: The stack is not empty.
27     //Returns the top symbol on the stack and removes that
28     //top symbol from the stack.
29     bool empty( ) const;
30     //Returns true if the stack is empty. Returns false otherwise.
31     private:
32     StackFramePtr top;
33     };
34     //stackswitch
35     #endif //STACK_H
```

does this pop. Removing an item from a stack is called popping the item off the stack, and so we called the member function that does this pop.

The names push and pop derive from another way of visualizing a stack. A stack is analogous to a mechanism that is sometimes used to hold plates in a cafeteria. The mechanism stores plates in a hole in the countertop. There is a spring underneath the plates with its tension adjusted so that only the top plate protrudes above the countertop. If this sort of mechanism were used as a stack data structure, the data would be written on plates (which might violate some health laws, but still makes a good analogy). To add a plate to the stack, you put it on top of the other plates, and the weight of this new plate pushes down the spring. When you remove a plate, the plate below it pops into view.

Display 13.18 shows a simple program that illustrates how the Stack class is used. This program reads a word one letter at a time and places the letters in a stack. The program then removes the letters one by one and writes them to

# DISPLAY 13.18 Program Using the Stack Class (part 1 of 2)

```
1 //Program to demonstrate use of the Stack class.
2
3 #include <iostream>
4 #include "stack.h"
5 using namespace std;
6 using namespace stacksavitch;
7
8 int main( )
9 {
```