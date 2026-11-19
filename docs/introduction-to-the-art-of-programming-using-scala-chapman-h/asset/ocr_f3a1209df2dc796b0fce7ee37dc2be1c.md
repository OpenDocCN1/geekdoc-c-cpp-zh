```
def count(n:Int) {
if (n>=0) {
count(n-1)
println(n)
}
}
```

# 6.8 End of Chapter Material

# 6.8.1 Problem-Solving Approach

While recursion gives us much greater flexibility with the ability to repeat code an arbitrary number of times, it used the same constructs we had learned before and, for that reason, it does not increase the list of options we have for any given line. It only adds new ways to think about and use options we had before. This chapter did include one new type of statement/expression, the match conditional expression. That is now included along with if as a conditional option.

+   1. Call a function just for the side effects. Previously print or println were the only examples we had of this, but we can now be more general.
+   2. Declare something:
+      - A variable with val or var.
+      - A function with def. Inside of the function will be statements that can pull from any of these rules.
+   3. Assign a value to a variable.
+   4. Write a conditional statement:
+      - An if statement.
+      - A match statement.

# 6.8.2 Summary of Concepts

+   - The concept of recursion comes from mathematics where it is used to refer to a function that is defined in terms of itself:
+     - All recursive functions must have at least one base case that does not call itself in addition to at least one recursive case that does call itself.
+     - Lack of a base case leads to infinite recursion.
+   - In a programming context, a recursive function is one that calls itself.
+     - Recursion is used in this chapter to provide repetition.
+     - Typically an argument is passed in to the function, and on each subsequent call the argument is moved closer to the base case.