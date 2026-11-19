+   (2) If a parenthesis character "(" or ")" is scanned, simply ignore it and continue to scan the next character;
+   (2) If a variable or a value is scanned, push it onto the stack;
+   (3) If an operator (a symbol representing an operation) is scanned, the appropriate number (in the example above, the number is 2) of variables is popped out from the stack, and the operation applied to them;
+   (4) The result of the operation is pushed back onto the stack;
+   (5) The scan of the expression continues;
+   (6) After the expression has been completely scanned, the result is the only item left in the stack.

For example, if we evaluate the expression (- 5 (+ a b c)) on a stack-based processor, we start from the rightmost parenthesis and stop at the leftmost parenthesis, as shown in Figure 4.2.

![](bbox=[0.15, 0.34, 0.8, 0.59])

# Figure 4.2. Expression processed and the stack maps during processing.

The first stack map is the initial stack status. Following the algorithm above, parentheses are ignored and characters c, b, and a are pushed onto the stack (stack map 2 through 4). The operator * is scanned, a and b are popped out, multiplied and pushed back onto the stack (stack map 5). Then the operator + is scanned, the values of "a*b" and c are popped out, added, and pushed back onto the stack (stack map 6). Next, 5 is pushed onto the stack (stack map 7), and, finally, the operator - is scanned, the values of "a*b+c" and 5 are popped out, subtracted, and pushed back onto the stack (stack map 8).

# 4.3 Basic Scheme terminology

This section introduces basic terminology used in this chapter.

**Primitive:** A primitive is a predefined operation in Scheme. These operations cannot or do not need to be defined in terms of anything simpler. When we use a Scheme environment, we, in fact, use the set of primitives to build our applications. For example, the following operations are examples of the primitives:

```
(+ 3 6)
```