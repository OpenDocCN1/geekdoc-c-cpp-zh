```
14 super( message );
15 } // end one-argument EmptyStackException constructor
16 } // end class EmptyStackException
```

Fig. 21.8 | EmptyStackException class declaration. (Part 2 of 2)

As with generic methods, when a generic class is compiled, the compiler performs erasure on the class’s type parameters and replaces them with their upper bounds. For class Stack (Fig. 21.7), no upper bound is specified, so the default upper bound, Object, is used. The scope of a generic class’s type parameter is the entire class. However, type parameters cannot be used in a class’s static variable declarations.

# Testing the Generic Stack Class of Fig. 21.7

Now, let’s consider the application (Fig. 21.9) that uses the Stack generic class (Fig. 21.7). Lines 12–13 create and initialize variables of type Stack<Double> (pronounced “Stack of Double”) and Stack<Integer> (pronounced “Stack of Integer”). The types Double and Integer are known as the Stack’s type arguments. The compiler uses them to replace the type parameters so that it can perform type checking and insert cast operations as necessary. We’ll discuss the cast operations in more detail shortly. Lines 12–13 instantiate doubleStack with a capacity of 5 and integerStack with a capacity of 10 (the default). Lines 16–17 and 20–21 call methods testPushDouble (lines 25–36), testPopDouble (lines 39–59), testPushInteger (lines 62–73) and testPopInteger (lines 76–96), respectively, to demonstrate the two Stacks in this example.

```
// Fig. 21.9: StackTest.java
// Stack generic class test program.

public class StackTest
{
   public static void main( String[] args )
   {
      double[] doubleElements = { 1.1, 2.2, 3.3, 4.4, 5.5 };
      int[] integerElements = { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };

      // Create a Stack<Double> and a Stack<Integer>
      Stack< Double > doubleStack = new Stack< Double >( 5 );
      Stack< Integer > integerStack = new Stack< Integer >();

      // push elements of doubleElements onto doubleStack
      testPushDouble( doubleStack, doubleElements );
      testPopDouble( doubleStack ); // pop from doubleStack

      // push elements of integerElements onto integerStack
      testPushInteger( integerStack, integerElements );
      testPopInteger( integerStack ); // pop from integerStack
   } // end main
}
```

Fig. 21.9 | Stack generic class test program. (Part 1 of 3).