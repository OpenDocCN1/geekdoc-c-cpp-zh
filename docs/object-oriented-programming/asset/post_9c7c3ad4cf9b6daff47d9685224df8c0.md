
![](img/f9857ae7ef08568f471b41c07cb64954_216_0.png)

Figure 3: Showing the Output of the OctalRep Class

## Hexadecimal Literals

The hexadecimal representation of an integer number has base 16. It uses 10 digits and 6 special symbols/characters to represent numbers. The digits used by hexadecimal notation are 0 to 9 and the special symbols used are a, b, c, d, e, and f. The representation of 0-9 in the hexadecimal notation is the same as in the decimal notation. The respective representations of 10 to 15 in the hexadecimal notation are as follows:

- 10 a or A
- 11 b or B
- 12 c or C
- 13 d or D
- 14 e or E
- 15 f or F

An important aspect that must be taken into consideration while representing integers in the hexadecimal notation is the prefix 0x (zero with x). All hexadecimal representations must start with 0x or 0X to intimate the JVM that the given number is in hexadecimal form. Listing 3 shows representation of the integer numbers in the hexadecimal notation (you can also find the HexaDecimalRep.java file on the CD in the code\chapter 3 folder):

Listing 3: Demonstrating Hexadecimal Representation

```
class HexaDecimalRep {
public static void main(String ar[]) {
int a=0x5; // value of a is equivalent to decimal 5
int b=0Xf; // value of b is equivalent to decimal 15
int c= 0xd; // value of c is equivalent to decimal 13
System.out.println("decimal five = "+a);
System.out.println("decimal fifteen = "+b);
System.out.println("decimal thirteen ="+c);
}
}
```

Figure 4 shows the output of the HexaDecimalRep class:

![](img/f9857ae7ef08568f471b41c07cb64954_216_1.png)

Figure 4: Executing the HexaDecimalRep Class

By default, all the three integer representations (decimal, octal, and hexadecimal) are considered to be of int type, but we can also assign these integer literals to long type of variables with a trailing l or L, as shown in the following code snippet:

```
long distance=65347L; // a decimal integer literal is assigned
long length=0xCCCL; // a hexadecimal integer literal is assigned
```

Now, after discussing all the three forms of representing Integer literals, let's discuss the floating-point literals, which provide fractional values to variables.

## Floating-Point Literals

In a Java program, the whole numbers are represented as integers but a fractional number is represented and assigned using floating-point values. The source code representation of floating-point values in a Java program is called floating-point literals. A floating point number consists of integer numbers and a decimal point, as shown in the following code snippet:

```
double distance=43213.13245;
```

In the preceding code snippet, you have represented a floating-point literal as 43213.13245 in which the first part is 43213, followed by a decimal point (.), and the second part is 13245.

In Java programming language, by default, the floating-point literals are defined as double that has a width of 64 bits. If you assign a floating-point literal to a float type of variable, without using postfix F, a compilation error is generated. The error states the possible loss of precision as the width of float datatype is 32 bits.

Listing 4: Demonstrating Floating-Point Representation through the Float Datatype

```
class FloatingPointRep {
    public static void main(String ar[]) {
        float height=6.45; // this statement will generate error
        System.out.println("Height="+height);
    }
}
```

When the FloatingPointRep.java file is compiled, a compilation error is produced as shown in Figure 5:

![](img/f9857ae7ef08568f471b41c07cb64954_217_0.png)

Figure 5: Displaying Possible Loss of Precision Error

Figure 5 shows that the compiler generates an error showing that the literal assigned to the height variable needs to be float instead of double that has been assigned to it. The compilation error stating the possible loss of precision occurs because the variable on left has narrow width than the literal being assigned in it.

To avoid such compilation errors, you can explicitly take the responsibility of loss of precision in your program, which means that you can add F or f at the end of floating-point literal assigned. When the compiler comes across the floating-point literal with a postfix F or f, it concludes that the programmer is aware of the possible loss of precision and therefore the compiler does not show any error. The following code snippet shows the correct implementation of the floating-point literals through float datatype in the FloatingPointRep class:

```
class FloatingPointRep {
public static void main(String arr[]) {
float height=6.45f;
System.out.println("Height="+height);
}
}
```

In the preceding code snippet, f is added at the end of the floating-point literal 6.45 to explicitly imitate the compiler that the programmer is aware of the possible loss of precision, so that it does not generate any compilation error.

Similarly, you can also specify D or d to a floating-point literal while assigning it to a double datatype, but it is optional because by default the floating-point literals are double values. The following code snippet shows an example, in which D is added while assigning a double value to the height variable:

```
double height=67582.4545d;
double height=67582.4545;
```

In the preceding code snippet, both the representations are same and correct, although D has not been used in the second representation. If a floating-point literal contains a comma (,) in place of decimal point (.) then it is incorrect. Consider the following code snippet:

```
double distance=1245,675; //this representation is incorrect and the compiler will generate an error
```

Apart from integer and floating-point literals, we also have boolean literals which can have either true or false as their value. Now, let’s discuss the boolean literals in detail.

## Boolean Literals

In Java, boolean values are the result of conditions, which return either true or false. The source code representation of the boolean values is called boolean literals. The possible two boolean literals are true and false. You must know that unlike C and C++ programming languages, in Java, the boolean literals cannot be represented in the form of numbers as 0 for false and 1 or any other number for true. In other words, the Java programming language does not support any number for true and false boolean literals. Consider the following code snippet to demonstrate the assignment of a boolean variable:

```
boolean status=true; // no error
boolean status=1; // will generate compilation error
```

In the preceding code snippet, the first assignment of the `boolean` literal is correct and executes without any compilation error. However, the second assignment of `boolean` literal is incorrect as 1 is assigned to a boolean datatype leading to a compilation error. Listing 5 shows the BooleanRep class where a compilation error is generated due to incorrect assignment of `boolean` literal (you can find the BooleanRep.java file on the CD in the code/chapter 3 folder):

Listing 5: Demonstrating the Boolean Literal Representation

```
class BooleanRep {
public static void main(String ar[]) {
boolean status=1; // this statement will generate error
if(status) {
System.out.println("Here Status = "+status);
}
}
}
```

When the BooleanRep.java file is compiled, it generates a compilation error as shown in Figure 6:

![](img/f9857ae7ef08568f471b41c07cb64954_219_0.png)

Figure 6: Displaying Incompatible Types Error

Figure 6 shows the compilation error stating the incompatible types, that is, instead of assigning a `boolean` value to a `boolean` type status variable, an `int` value is assigned. The following code snippet shows the correct initialization of the status variable in the BooleanRep class:

```
class BooleanRep {
public static void main(String ar[]) {
boolean status=true;
if(status) {
System.out.println("Here Status = "+status);
}
}
}
```

To represent characters in a program, Java provides us with character literals. Let's now study about character literals in detail.
