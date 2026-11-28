Overloading operators is done primarily to make our code look cleaner. It is what's called *syntactic sugar*. Anything that you can do with an operator, you could have done with a method. Overloading an operator is sometimes more readable though.

Just because you *can* overload operators, doesn't mean you *should*. Imagine that you overload an operator to help you do something totally unexpected. If it isn't clear what your overloaded operator does, you'll cause yourself and others lots of problems. It's for this reason that Java and other languages, erring on the side of being overly cautious, have chosen to not even allow operator overloading. The rule to follow is to only overload operators that have a single, clear, intuitive, and widely accepted use.

With our operators defined, we can use them with the same syntax that we've seen before:

```
Vector a = new Vector(5, 2);
Vector b = new Vector(-3, 4);
Vector result = a + b;    // We use the operator overload here.
// At this point, result is <2, 6>.
```

+   **Try It Out!**
+   **3D Vectors.** Make a Vector class like the one we've created here, but instead of just x and y, also add in z. You'll need to add another property, and the constructor will be a little different. Add operators that do the following:
+   
+   * Add two 3D vectors together. (1, 2, 3) + (3, 3, 3) should be (4, 5, 6).
+   * Subtract one 3D vector from another. (1, 2, 3) - (3, 3, 3) should be (-2, -1, 0).
+   * Negate a 3D vector. For example, using the negative sign on (2, 0, -4) should be (-2, 0, 4).
+   * Multiply a vector by a number (scalar) so (1, 2, 3) * 4 should be (4, 8, 12).
+   * Divide a vector by a number (scalar) so (2, 4, 6) / 2 should be (1, 2, 3).
+   
+   Additionally, write some code to run some tests on your newly created 3D vector class and check to see if everything is working.

+   **Try It Out!**
+   **Operator Overloading Quiz.** Answer the following questions to check your understanding. When you're done, check your answers against the ones below. If you missed something, go back and review the section that talks about it.
+   
+   1. True/False. Operator overloading means providing a definition for what the built-in operators do for your own types.
+   2. True/False. You can define your own, brand new operator using operator overloading.
+   3. True/False. All operators in C# can be overloaded.
+   4. True/False. Operator overloads must be public.
+   5. True/False. Operator overloads must be static.

Answers: (1) True. (2) False. (3) False. (4) True. (5) True.