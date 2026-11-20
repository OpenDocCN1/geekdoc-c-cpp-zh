```
private List<E> stacklist;
// constructor
public Stack() { stacklist = new List<E>("stack"); }
// add object to stack
public void push(E object) { stacklist.insertAtFront(object); }
// remove element from stack
public E pop() throws NoSuchElementException {
   return stacklist.removeFromFront();
}
// determine if stack is empty
public boolean isEmpty() { return stacklist.isEmpty(); }
// output stack contents
public void print() { stacklist.print(); }
```

Fig. 21.9 | Stack uses a composed List object. (Part 2 of 2.)

# Stack<E> Methods

Class Stack<E> has four methods—push, pop, isEmpty and print—which are essentially List<E>’s insertAtFront, removeFromFront, isEmpty and print methods. List<E>’s other methods (such as insertAtBack and removeFromBack) should not be accessible to Stack<E> client code—composing a private List<E> (line 8) to implement our Stack<E>’s capabilities, rather than inheritance, enables us to hide the remaining List<E> methods.

We implement each Stack<E> method as a call to a List<E> method. This is called delegation—each Stack<E> method delegates its work to the appropriate List<E> method. In particular, Stack<E> delegates to calls to List<E> methods insertAtFront (line 14), removeFromFront (line 18), isEmpty (line 22) and print (line 25).

# Testing Class Stack<E>

Class StackTest (Fig. 21.10) creates a Stack<Integer> object called stack (line 8). The program pushes ints onto the stack (lines 11, 13, 15 and 17). Autoboxing converts each argument to an Integer. Lines 21–33 pop the objects from the stack. If pop is invoked on an empty stack, the method throws a NoSuchElementException. In this case, the program displays the exception’s stack trace, which shows the methods on the program-execution stack at the time the exception occurred. The program outputs the contents of the stack after each pop operation. Use the following commands to compile and run class StackTest:

```
javac -cp ... StackTest.java
java -cp ... StackTest
```

```
1 // Fig. 21.10: StackTest.java
2 // Stack manipulation program.
3 import com.deitel.datastructures.Stack;
```

Fig. 21.10 | Stack manipulation program. (Part 1 of 2.)