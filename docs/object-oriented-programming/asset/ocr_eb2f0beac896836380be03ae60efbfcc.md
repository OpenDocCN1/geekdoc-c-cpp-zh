![](bbox=[0.326, 0.146, 0.742, 0.233])

# Figure 3: Showing the Output of the OctalRep Class

# Hexadecimal Literals

The hexadecimal representation of an integer number has base 16. It uses 10 digits and 6 special symbols/characters to represent numbers. The digits used by hexadecimal notation are 0 to 9 and the special symbols used are a, b, c, d, e, and f. The representation of 0-9 in the hexadecimal notation is the same as in the decimal notation. The respective representations of 10 to 15 in the hexadecimal notation are as follows:

+   - 10 a or A
+   - 11 b or B
+   - 12 c or C
+   - 13 d or D
+   - 14 e or E
+   - 15 f or F

An important aspect that must be taken into consideration while representing integers in the hexadecimal notation is the prefix 0x (zero with x). All hexadecimal representations must start with 0x or 0X to intimate the JVM that the given number is in hexadecimal form. Listing 3 shows representation of the integer numbers in the hexadecimal notation (you can also find the HexaDecimalRep.java file on the CD in the code\chapter 3 folder):

# Listing 3: Demonstrating Hexadecimal Representation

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

![](bbox=[0.303, 0.728, 0.759, 0.826])

# Figure 4: Executing the HexaDecimalRep Class