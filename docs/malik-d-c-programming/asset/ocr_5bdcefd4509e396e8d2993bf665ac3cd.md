# # Chapter 17

+   1. a. true; b. false; c. false; d. true; e. false; f. true; g. false; h. false; i. true; j. false; k. true; l. false; m. false; n. false

+   3. 4

+   5. 13 5 12
+   num1 = 15
+   num2 = 21

+   7. secretNum = 226

+   9. a. 40 b. 11 c. 2 d. 70

+   11. a. (x + y) * z - w
+   b. x * y / z + w
+   c. x * (y + z) - w

+   13. 1 16 27 16 5

+   15. If the stack is nonempty, the statement stack.top(); returns the top element of the stack, and the statement stack.pop(); removes the top element of the stack.

```
17. template <class elemType>
elemType second(stackType<elemType> stack)
{
elemType temp1, temp2;
if (stack.isEmptyStack())
{
cout << "Stack is empty." << endl;
exit(0); //terminate the program
}
temp1 = stack.top();
stack.pop();
if (stack.isEmptyStack())
{
cout << "Stack has only one element." << endl;
exit(0); //terminate the program
}
temp2 = stack.top();
stack.push(temp1);
}
return temp2;
```

+   19. 48 72 0 15
+   stack: 36
+   queue: 0 88 10 52 67

+   21. a. queueFront = 50; queueRear = 0.
+   b. queueFront = 51; queueRear = 99.