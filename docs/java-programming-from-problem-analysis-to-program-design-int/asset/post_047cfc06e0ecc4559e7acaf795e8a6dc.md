
The complete program is as follows:

```java
// Program: Print a triangle of stars
// Given the number of lines, this program prints a triangle of
// stars.

import java.util.*;

public class TriangleOfStars
{
    static Scanner console = new Scanner(System.in);

    public static void main(String[] args)
    {
        int numberOfLines;
        int numberOfBlanks;
        int counter = 1;

        System.out.print("Enter the number of star lines "
                + "(1 to 20) to be printed: ");
        numberOfLines = console.nextInt();
        System.out.println();

        while (numberOfLines < 0 || numberOfLines > 20)
        {
            System.out.println("The number of star lines should "
                    + "be between 1 and 20.");
            System.out.print("Enter the number of star lines "
                    + "(1 to 20) to be printed: ");
            numberOfLines = console.nextInt();
            System.out.println();
        }

        numberOfBlanks = 30;

        for (counter = 1; counter <= numberOfLines; counter++)
        {
            printStars(numberOfBlanks, counter);
            numberOfBlanks--;
        }
    } // end main

    public static void printStars(int blanks, int starsInLine)
    {
        int count = 1;

        for (count = 1; count <= blanks; count++)
            System.out.print(" ");

        for (count = 1; count <= starsInLine; count++)
            System.out.print("*");

        System.out.println();
    } //end printStars
}
```

## Sample Run: (In this sample run, the user input is shaded.)

Enter the number of star lines (1 to 20) to be printed: 10

![](img/385f0ac1812333f7bf8ea10e955cbe13_448_0.png)

In the method main, the user is first asked to specify how many lines of stars to print. (In this program, the user is restricted to 20 lines because a triangular grid of up to 20 lines fits nicely on the screen.) Because the program is restricted to only 20 lines, the while loop in the method main ensures that the program prints the triangular grid of stars only if the number of lines is between 1 and 20.

## Primitive Data Type Variables as Parameters

In Chapter 3, you learned that Java has two categories of variables—primitive type variables and reference variables. Before considering examples of void methods with parameters, let’s make the following observation about variables of primitive types and reference variables. When a method is called, the value of the actual parameter is copied into the corresponding formal parameter. If a formal parameter is a variable of a primitive data type, then after copying the value of the actual parameter, there is no connection between the formal parameter and the actual parameter. That is, the formal parameter has its own copy of the data. Therefore, during program execution, the formal parameter manipulates the data stored in its own memory space. The program in Example 7-8 further illustrates how a formal parameter of a primitive data type works.

### EXAMPLE 7-8

```java
//Example 7-8
//Program illustrating how a formal parameter of a
//primitive data type works.

public class PrimitiveTypeParameters          //Line 2
{
   public static void main(String[] args)          //Line 3
   { //Line 4
       int number = 6; //Line 5
       System.out.println("Line 6: Before calling"
       + " the method "
       + "primFormalParam, "
       + "number = " + number); //Line 6
       primFormalParam(number); //Line 7
       System.out.println("Line 8: After calling "
       + "the method "
       + "primFormalParam, "
       + "number = " + number); //Line 8
   } //end main //Line 9
   public static void primFormalParam(int num) //Line 10
   { //Line 11
       System.out.println("Line 12: In the method "
       + "primFormalParam, "
       + "before changing, num = "
       + num); //Line 12
       num = 15; //Line 13
       System.out.println("Line 14: In the method "
       + "primFormalParam, "
       + "after changing, num = "
       + num); //Line 15
   } //end primFormalParam //Line 16
}
```

### Sample Run

- Line 6: Before calling the method primFormalParam, number = 6
- Line 12: In the method primFormalParam, before changing, number = 6
- Line 14: In the method primFormalParam, after changing, num = 15
- Line 8: After calling the method primFormalParam, number = 6

The preceding program works as follows. The execution begins at the method main. The statement in Line 5 declares and initializes the int variable number (see Figure 7-3).

![](img/385f0ac1812333f7bf8ea10e955cbe13_449_0.png)

FIGURE 7-3 The method main and its variable number

The statement in Line 6 outputs the value of number before calling the method primFormalParam. The statement in Line 7 calls the method primFormalParam. The value of the variable number is passed to the formal parameter num. Control now transfers to the method primFormalParam (see Figure 7-4).

![](img/385f0ac1812333f7bf8ea10e955cbe13_450_0.png)

FIGURE 7-4 The variables number and num before execution of the statement in Line 13

The statement in Line 12 outputs the value of num before changing its value. The statement in Line 13 changes the value of num to 15 (see Figure 7-5).

![](img/385f0ac1812333f7bf8ea10e955cbe13_450_1.png)

FIGURE 7-5 The variables number and num after execution of the statement in Line 13

The statement in Line 14 outputs the value of num. After this statement executes, the method primFormalParam exits and control goes back to the method main at Line 8 (see Figure 7-6).

![](img/385f0ac1812333f7bf8ea10e955cbe13_450_2.png)

FIGURE 7-6 The variables number and num after execution of the statement in Line 13

The statement in Line 8 outputs the value of number after calling the method primFormalParam. As you can see from the output, the value of number, as shown by the output of the statements in Lines 6 and 8, remains the same even though the value of its corresponding formal parameter num was changed within the method primFormalParam.

After copying data, a formal parameter of the primitive data type has no connection with the actual parameter, so a formal parameter of the primitive data type cannot pass any result back to the calling method. When the method executes, any changes made to the formal parameters do not, in any way, affect the actual parameters. The actual parameter has no knowledge of what is happening to the formal parameter. Thus, formal parameters of the primitive data types cannot pass information outside the method; formal parameters of the primitive data types only provide a one-way link between the actual parameters and formal parameters.

## Reference Variables as Parameters

The program in Example 7-8 illustrates how a formal parameter of a primitive data type works. Now suppose that a formal parameter is a reference variable. Here, also, the value of the actual parameter is copied into the corresponding formal parameter, but there is a slight difference. Recall that a reference variable does not store data directly in its own memory space. We use the operator new to allocate memory for an object belonging to a specific class, and a reference variable of that class type contains the address of the allocated memory space. Therefore, when we pass the value of the actual parameter to the corresponding formal parameter, after copying the value of the actual parameter, both the actual and the formal parameters refer to the same memory space, that is, the same object. Therefore, if the formal parameter changes the value of the object, it also changes the value of the object of the actual parameter.

Because a reference variable contains the address (that is, memory location) of the actual data, both the formal and the value parameters refer to the same object. Therefore, reference variables can pass one or more values from a method and can change the value of the actual parameter.

Reference variables as parameters are useful in three situations:

- When you want to return more than one value from a method
- When the value of the actual object needs to be changed
- When passing the address would save memory space and time, relative to copying a large amount of data

## Parameters and Memory Allocation

When a method is called, memory for its formal parameters and variables declared in the body of the method, called local variables, is allocated in the method data area. The value of the actual parameter is copied into the memory cell of its corresponding formal parameter. If the parameter is an object (of a class type), both the actual parameter and the formal parameter refer to the same memory space.

## Reference Variables of the String Type as Parameters: A Precaution

Recall that reference variables do not directly contain the data. Reference variables contain the address of the memory space where the data is stored. We use the operator new to
