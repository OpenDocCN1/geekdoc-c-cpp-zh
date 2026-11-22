# The Arithmetic Operators

The operators that are used to perform arithmetic operations are called arithmetic operators, such as addition (+), subtraction (-), and multiplication (*). Table 1 explains the arithmetic operators supported in Java:

| Arithmetic operator | Description |
|---|---|
| + | Addition |
| - | Subtraction |
| * | Multiplication |
| / | Division |
| % | Modulus |

The arithmetic operators are used to perform mathematical operations as in algebra. You can perform the addition and subtraction operations in either integers or double numbers. Listing 1 shows the addition and subtraction of integers in the IntAddSub class (you can find the IntAddSub.java file on the CD in the code\chapter 4 folder):

+   Listing 1: Showing the IntAddSub.java File

```
/* Addition and Subtracting Integer numbers in this program */
class IntAddSub {
public static void main(String args[]) {
int a = 50;
int b = 30;
System.out.println("First Number is:" +a);
System.out.println("Second Number is:" +b);
int c = a + b;
System.out.println("Addition of two numbers is:" + c);
c = a-b;
System.out.println("Subtraction of two numbers is:" + c);
}
}
```

In Listing 1, the two integer numbers a and b are added and the resultant value is displayed. Similarly, these two numbers are subtracted and their output is displayed. Figure 1 shows the compilation and execution of the IntAddSub class:

![](bbox=[0.355, 0.678, 0.705, 0.788])

+   Figure 1: Displaying Output of the IntAddSub Class

Now after understanding the addition and subtraction of integer numbers, let s now discuss the addition and subtraction of the double values. Listing 2 shows the addition and