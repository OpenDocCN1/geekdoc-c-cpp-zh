
| Unit | Symbol | Bits/Bytes |
| :--- | :--- | :--- |
| Byte | | 8 bits |
| Kilobyte | KB | 2^10 bytes = 1024 bytes |
| Megabyte | MB | 1024 KB = 2^10 KB = 2^20 bytes = 1,048,576 bytes |
| Gigabyte | GB | 1024 MB = 2^10 MB = 2^30 bytes = 1,073,741,824 bytes |
| Terabyte | TB | 1024 GB = 2^10 GB = 2^40 bytes = 1,099,511,627,776 bytes |
| Petabyte | PB | 1024 TB = 2^10 TB = 2^50 bytes = 1,125,899,906,842,624 bytes |
| Exabyte | EB | 1024 PB = 2^10 PB = 2^60 bytes = 1,152,921,504,606,846,976 bytes |
| Zettabyte | ZB | 1024 EB = 2^10 EB = 2^70 bytes = 1,180,591,620,717,411,303,424 bytes |

Every letter, number, or special symbol (such as * or ( ) on your keyboard is encoded as a sequence of bits, each having a unique representation. The most commonly used encoding scheme on personal computers is the seven-bit **American Standard Code for Information Interchange (ASCII)**. The ASCII data set consists of 128 characters, numbered 0 through 127. (Note that 2^7 = 128 and 2^8 = 256.) That is, in ASCII data set, the position of the first character is 0, the position of the second character is 1, and so on. In this scheme, A is encoded as 1000001. In fact, A is the 66th character in the ASCII character code, but its position is 65 because the position of the first character is 0. Furthermore, 1000001 is the binary representation of 65. The character 3 is encoded as 0110011. For a complete list of the printable ASCII character set, refer to Appendix C.

**NOTE:** The number system that we use in our daily life is called the **decimal system or base 10**. Because everything inside a computer is represented as a sequence of 0s and 1s, that is, binary numbers, the number system that a computer uses is called binary or **base 2**. We indicated in the preceding paragraph that the number 10000001 is the binary representation of 65. Appendix D describes how to convert a number from base 10 to base 2 and vice versa. Appendix D also describes how to convert a number between base 2 and base 16 (hexadecimal) and between base 2 and base 8 (octal).

Inside the computer, every character is represented as a sequence of eight bits, that is, as a byte. Because ASCII is a seven-bit code, you must add 0 to the left of the ASCII encoding of a character. Hence, inside the computer, the character A is represented as 01000001, and the character 3 is represented as 00110011.

Other encoding schemes include Unicode, which is a more recent development. **Unicode** consists of 65,536 characters. To store a Unicode character, you need two bytes. Java uses the Unicode character set. Therefore, in Java, every character is represented as a sequence of 16 bits, that is, 2 bytes. In Unicode, the character `A` is represented as 0000000001000001.

The ASCII character set is a subset of Unicode; the first 128 characters of Unicode are the same as the characters in ASCII. If you are dealing with only the English language, the ASCII character set is sufficient to write Java programs. The advantage of the Unicode character set is that symbols from languages other than English can be handled easily.

## Evolution of Programming Languages

The most basic computer language, machine language, provides program instructions in bits. Even though most computers perform the same kinds of operations, the designers of different CPUs sometimes choose different sets of binary codes to perform those operations. Therefore, the machine language of one computer is not necessarily the same as the machine language of another computer. The only consistency among computers is that in any computer, all data are stored and manipulated as a binary code.

Early computers were programmed in machine language. To see how instructions are written in machine language, suppose you want to use the equation: `wages = rate * hours`

to calculate weekly wages. Assume that the memory locations of `rate`, `hours`, and `wages` are 010001, 010010, and 010011, respectively. Further suppose that the binary code 100100 stands for load, 100110 stands for multiplication, and 100010 stands for store. In machine language, you might need the following sequence of instructions to calculate the weekly wages:

```
100100 010001
100110 010010
100010 010011
```

To represent the weekly wages equation in machine language, the programmer had to remember the machine language codes for various operations. Also, to manipulate data, the programmer had to remember the locations of the data in main memory. Remembering specific codes made programming difficult and error prone.

Assembly languages were developed to make the programmer's job easier. In **assembly language**, an instruction is an easy-to-remember form called a **mnemonic**. Table 1-2 shows some examples of instructions in assembly language and their corresponding machine language code.

| Assembly Language | Machine Language |
| :--- | :--- |
| LOAD | 100100 |
| STOR | 100010 |
| MULT | 100110 |
| ADD | 100101 |
| SUB | 100011 |

Using assembly language instructions, you can write the equation to calculate the weekly wages as follows:

```
LOAD rate
MULT hours
STOR wages
```

As you can see, it is much easier to write instructions in assembly language. However, a computer cannot execute assembly language instructions directly. The instructions first have to be translated into machine language. A program called an assembler translates the assembly language instructions into machine language.

**Assembler:** A program that translates a program written in assembly language into an equivalent program in machine language.

Moving from machine language to assembly language made programming easier, but a programmer was still forced to think in terms of individual machine instructions. The next step toward making programming easier was to devise high-level languages that were closer to spoken languages, such as English and Spanish. Basic, FORTRAN, COBOL, Pascal, C, C++, and Java are all high-level languages. You will learn the high-level language Java in this book.

In Java, you write the weekly wages equation as follows:

```
wages = rate * hours;
```

The instruction written in Java is much easier to understand and is self-explanatory to a novice user who is familiar with basic arithmetic. As in the case of assembly language, however, the computer cannot directly execute instructions written in a high-level language. To run on a computer, these Java instructions first need to be translated into an intermediate language called bytecode and then interpreted into a particular machine language. A program called a compiler translates instructions written in Java into bytecode.

**Compiler:** A program that translates a program written in a high-level language into the equivalent machine language. (In the case of Java, this machine language is the bytecode.)

Recall that the computer understands only machine language. Moreover, different types of CPUs use different machine languages. To make Java programs **machine independent**, that is, able to run on many different types of computer platforms, the designers of Java introduced a hypothetical computer called the **Java Virtual Machine (JVM)**. In fact, bytecode is the machine language for the JVM.

**NOTE** In languages such as C and C++, the compiler translates the source code directly into the machine language of your computer's CPU. For such languages, a different compiler is needed for each type of CPU. Therefore, programs in these languages are not easily portable from one type of machine to another. The source code must be recompiled for each type of CPU. To make Java programs machine independent and easily portable, and to allow them to run on a Web browser, the designers of Java introduced the Java Virtual Machine (JVM) and bytecode as the (machine) language of this machine. It is easier to translate a bytecode into a particular type of CPU. This concept is covered further in the following section, Processing a Java Program.

## Processing a Java Program

Java has two types of programs—applications and applets. The following is an example of a Java application program:

```
public class MyFirstJavaProgram
{
   public static void main(String[] args)
   {
      System.out.println("My first Java program.");
   }
}
```

At this point you need not be too concerned with the details of this program. However, if you run (execute) this program, it will display the following line on the screen:

My first Java program.

Recall that a computer can understand only machine language. Therefore, in order to run this program successfully, the code must first be translated into the machine language. In this section we review the steps required to execute programs written in Java.

To process a program written in Java, you carry out the following steps, as illustrated in Figure 1-3.

- 1. You use a text editor, such as Notepad, to create (that is, type) a program in Java following the rules, or syntax, of the language. This program is called the **source program**. The program must be saved in a text file named ClassName.java, where ClassName is the name of the Java program contained in the file. For example, in the Java program
