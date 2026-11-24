# Software Maintenance Tips

+   1. Break a long block of code into smaller chunks that have distinct purposes.
+   2. Identify portions of the code that you are sure you can ignore.
+   3. Focus on those code sections that are clearly related to the maintenance task.
+   4. Make sure that you understand which changes are required. Ask questions about anything that is unclear. Formally, this information would be written as a specification document.
+   5. Consider the major steps that you’ve identified in the existing code. Then establish how you would solve the maintenance task within that overall approach. For example, in a simple application whose steps are input, process, and output, think about how the task relates to each of these steps. It doesn’t help to develop a solution for a maintenance task that takes a completely different approach from the existing code. You must work within the given context.
+   6. Look for how your changes affect other parts of the application. If you’re changing the content of an existing variable, check whether it is used elsewhere and how it is used.
+   7. Document your changes. In our example, we highlighted the updated code. Some companies have standards for how code changes are recorded. For example, each line may have a comment that identifies the programmer and the date of the change. There are also code management tools that automatically record this information.

+   **QUICK CHECK**
+   2.2.1 What is an exit status? (p. 66)
+   2.2.2 What value is given to the exit status on most computing systems when a program completes successfully? (p. 66)
+   2.2.3 What is a block (compound statement)? (p. 66)
+   2.2.4 What is an example of a block in this section? (p. 66)
+   2.2.5 What are the five statements discussed in this section? (p. 67)
+   2.2.6 What character is used to terminate a statement? (p. 67)
+   2.2.7 Which statement does not need to be terminated? (p. 67)
+   2.2.8 What compilation phase expands #include<iostream>? (p. 68)
+   2.2.9 What is the #include called? (p. 69)
+   2.2.10 Every standard header file declares all of its identifiers to be in a “hidden” place called std. What is the general term used for std? (p. 69)
+   2.2.11 Fill in the blanks in the following statements, which appear at the beginning of a program. (pp. 70–72)
+   #include <______>
+   #include <______>
+   using namespace ______ ;