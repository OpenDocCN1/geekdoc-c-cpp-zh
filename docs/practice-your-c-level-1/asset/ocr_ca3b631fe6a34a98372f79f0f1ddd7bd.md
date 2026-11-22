| No. | Question | Answer |
|---|---|---|
| 7. | What are the different ways in which you can pass variables to a method? | You can pass variables to a method in one of the following two ways:
1. By value
2. By reference |
| 8. | What does the term passing by value mean? | It means merely passing the value of the variable at hand to the called method.
For example, if I have a variable x which has a value of 27 and I pass the variable by value to a method, it means I simply passed the value 27 to the method. The method that I am passing the value to doesn't know anything about x itself, just the value of what x contains. |
| 9. | What does the term passing by reference mean? | It means passing the actual variable to the called method. Continuing with the example of x=27 above, if I pass the variable x by reference, it means I actually pass x itself to the called method, rather than just passing the value 27 to the method.
The main feature of passing by reference is that when I pass by reference, the called method can modify the value in the variable I passed to it; whereas in calling by value, in a sense I didn't pass any variable to it, I only passed a value, so there really is no variable to modify. |
| 10. | What are the three ways a method can directly return values to its caller? | 1. By the return type indicated in the method declaration
2. By using a ref parameter, which is a type of passing by reference
3. By using an out parameter, which also is a way of passing by reference |
| 11. | What is the difference between a ref parameter and the out parameter? | ref requires that the calling method initialize the variable in question before it is passed. The called method is free to change the ref parameter that is passed to it.
out mandates that the variable be assigned a value by the called method before it is sent back. |
| 12. | Why would you prefer to use call by reference over receiving the returned value via the method declaration? | One reason for this preference is that calling by reference ensures that the variable that is passed by reference is directly modified, rather than the called method returning a value that the calling method then has to assign to a variable.
Another reason for passing by reference is that only one value can be passed back directly via the return parameter of a method (unless the returned variable is a data structure of some sort, which has to be explicitly defined (either a class, a structure or tuple), whereas when you pass variables by reference to a method, there is no limit to the number of variables in the method declaration that can be modified by the called method. |
| 13. | Write a static method named addIntegers with a return type of void that adds two integers and returns the resulting integer value in a third integer parameter to the calling method via a ref parameter.
To test the method, pass two integer values of choice from Main to addIntegers and have Main print out the result. | using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void addIntegers(int a, int b, ref int c)
        {
            c = a + b;
        }
        static void Main(string[] args)
        {
            int total = 0; // Because we are passing using ref,
            // we have to initialize this first
            addIntegers(5, 2, ref total);
            Console.WriteLine(total);
            Console.ReadKey();
        }
    }
} |
| 14. | Rewrite the preceding exercise, returning the resulting integer via | Modify the code above as follows: |