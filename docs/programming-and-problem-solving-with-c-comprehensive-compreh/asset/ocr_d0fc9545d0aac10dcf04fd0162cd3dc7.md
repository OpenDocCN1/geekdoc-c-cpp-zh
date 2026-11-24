+   d. user-defined specialization (of a template)
+   e. template argument

+   6. Consider this function call:
+   
+   `DoThis<float>(3.85)`
+   
+   a. Which item is the template argument?
+   b. Which item is the function argument?
+   c. Could the call be written as `DoThis(3.85)`?

+   7. Which C++ control structure should you use if you think an operation might throw an exception?

+   8. Which C++ statement raises an exception?

+   9. Which part of the try-catch statement must be written with a formal parameter?

+   10. Mark the following statements as true or false. If a statement is false, explain why.
+   
+   a. There can be only one catch-clause for each try-catch statement.
+   b. A catch-clause is an exception handler.
+   c. A throw statement must be located within a try-clause.

+   11. In the WriteToFile function of Section 16.4:
+   
+   a. What would happen if we deleted the throw statement in the exception handler?
+   b. What would happen if we changed throw to return?

+   12. Consider the division-by-zero program at the end of Section 16.4. How would you change the main function so that the program terminates if a denominator is found to be 0?

+   13. What happens if you call a function that throws an exception, without placing the call in a try-clause?

+   14. What does the following statement do if it is written within an exception handler?
+   
+   throw;

+   15. Which type of exception would be written as the parameter of a catch-clause if the try-clause is calling new and we want to check whether the free store has run out of space?