# Decimal Literals

The decimal literals are commonly used to represent numbers in real life. They have base 10 and use digits between 0-9 to represent all numbers. The decimal representation of an integer number does not use any prefix as compared to other forms of representing integers. Listing 1 shows representation of the decimal literal (you can find the DecimalRep.java file on the CD in the code/chapter 3 folder):

# Listing 1: Demonstrating Decimal Representation

```
class DecimalRep {
public static void main(String args[]) {
int sixteen=16;
System.out.println("Decimal Sixteen="+sixteen);
}
}
```

In Listing 1, an integer value (16) is represented in decimal notation, which is assigned to an int type variable sixteen. Here, you can notice that no prefix is used with (16); however, in the case of octal and hexadecimal literals, the prefix is used. Figure 2 shows the output of the DecimalRep class:

![](bbox=[0.31, 0.43, 0.74, 0.51])

# Figure 2: Executing the DecimalRep Class

# Octal Literals

The other way of representing integer numbers is octal representation, which has base 8. It uses only 8 digits, from 0 to 7, to represent all the numbers. In Java, the octal numbers are preceded with a prefix 0 (zero), which notifies the compiler that the number is represented in the octal form. Listing 2 shows representation of the octal literals (you can find the OctalRep.java file on the CD in the code/chapter 3 folder):

# Listing 2: Octal Representation

```
class OctalRep {
public static void main(String args[]) {
int five=05; // value of five is equal to decimal 5
int eight=010; // value of eight is equal to decimal 8
int ten=012; // value of ten is equal to decimal 10
System.out.println("octal value 012 is equivalent to "+ten+" in decimal");
}
}
```

In Listing 2, five, eight, and ten are integer variables, which are being assigned with octal literals. Notice a prefix 0 (zero) in all the octal numbers, which intimates the JVM that the numbers assigned are in octal representation. Figure 3 shows the compilation and execution of the OctalRep class: