+   15. What is wrong with the following function?
+   
+   void Power (int& x, int& y, int& result)
+   {
+       result = 1;
+       while (y > 0)
+       {
+           result = result * x;
+           y--;
+       }
+   }

+   16. A local variable can be referenced anywhere within the block in which it is declared. True or false?

+   17. Functions can be called from other functions in addition to main. True or false?

+   18. What would be the precondition for a function that reads a file of integers and returns their mean?

# Programming Warm-Up Exercises

+   1. Write the heading for a void function called Max that has three int parameters: num1, num2, and greatest. The first two parameters receive data from the caller, and greatest returns a value. Document the data flow of the parameters with appropriate comments.

+   2. Write the function prototype for the function in Exercise 1.

+   3. Write the function definition of the function in Exercise 1 so that it returns the greatest of the two input parameters.

+   4. Write the heading for a void function called GetLeast that takes an ifstream parameter called infile as an input parameter that is changed, and that has an int parameter called lowest that returns a value. Document the data flow of the parameters with appropriate comments.

+   5. Write the function prototype for the function in Exercise 4.

+   6. Write the function definition for the function in Exercise 4 so that it reads all of infile as a series of int values and returns the lowest integer input from infile.

+   7. Add comments to the function definition you wrote in Exercise 6 that state its precondition and postcondition.

+   8. Write the heading for a function called Reverse that takes two string parameters. In the second parameter, the function returns a string that is the