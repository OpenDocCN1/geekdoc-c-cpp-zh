```
// remove all elements from Stack
while (true) {
   popValue = stack.pop();
   System.out.printf("%s ", popValue);
}
}
catch(NoSuchElementException noSuchElementException) {
   System.out.println();
   noSuchElementException.printStackTrace();
}
}
}
```

```
Pushing elements onto doubleStack
1.1 2.2 3.3 4.4 5.5
Popping elements from doubleStack
5.5 4.4 3.3 2.2 1.1
java.util.EmptyStackException: Stack is empty, cannot pop
   at Stack.pop(Stack.java:28)
   at StackTest2.testPop(StackTest2.java:44)
   at StackTest2.main(StackTest2.java:16)
Pushing elements onto integerStack
1 2 3 4 5 6 7 8 9 10
Popping elements from integerStack
10 9 8 7 6 5 4 3 2 1
java.util.NoSuchElementException: Stack is empty, cannot pop
   at Stack.pop(Stack.java:28)
   at StackTest2.testPop(StackTest2.java:44)
   at StackTest2.main(StackTest2.java:20)
```

# Fig. 20.9 | Passing generic Stack objects to generic methods. (Part 2 of 2).

Lines 11–12 create the Stack<Double> and Stack<Integer> objects, respectively. Lines 15–16 and 19–20 invoke generic methods testPop and testPop to test the Stack objects. Type parameters can represent only reference types, so to be able to pass arrays doubleElements and integerElements to generic method testPush, the arrays declared in lines 7–8 must be declared with the wrapper types Double and Integer. When these arrays are initialized with primitive values, the compiler autoboxes each primitive value.

Generic method testPush (lines 24–33) uses type parameter E (specified at line 24) to represent the data type stored in the Stack<E>. The generic method takes three arguments—a String that represents the name of the Stack<E> object for output purposes, a reference to an object of type Stack<E> and an array of type E—the type of elements that will be pushed onto Stack<E>. The compiler enforces consistency between the type of the Stack and the elements that will be pushed onto the Stack when pop is invoked, which is the real value of the generic method call. Generic method testPop (lines 36–52) takes two arguments—a String that represents the name of the Stack<E> object for output purposes and a reference to an object of type Stack<E>.