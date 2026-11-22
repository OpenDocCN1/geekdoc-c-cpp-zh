# Chapter 11. The Char Type

The C# language presents the ability to manipulate single characters, whether they are of type char, or individual characters in a string. This chapter presents exercises pertaining to various aspects of the char type. Also exercises on the relationship between the char type and integers and individual elements of strings are presented.

The main classes utilized in this chapter are the classes Char and ConsoleKeyInfo.

| # | Question | Answer |
|---|---|---|
| 1. | What is Unicode? | Unicode is a convention by which characters from various languages are assigned a particular positive numerical value. The Unicode character range exceeds one million, however, most of the characters that are in use are in the range 0000(hex) to FFFF(hex) (0 to 65535 in number base 10), a range which can be represented in 2 bytes. |
| 2. | What is the char type? | The char type is a C# type that is used to represent Unicode characters. |
| 3. | What is the default Unicode encoding used for characters in C#? | The particular Unicode encoding known as UTF-16. It uses either 2 or 4 bytes to represent characters. (There are different ways that Unicode encode characters; these include UTF-8, UTF-16 and UTF-32). |
| 4. | How many bytes are used to represent a char in C#? | 2 bytes, which represents a range of 65536 numbers. Given that the char type is represented by positive integer values, the range of the numbers that these 2 bytes represent is 0 to 65535, which corresponds to the range of an unsigned short. Note however though, that there are certain Unicode characters that require 4 bytes for representation; these characters are represented in C# by 2 chars. |
| 5. | What numerical type corresponds most directly to the numerical range that a char will fit into? | An unsigned short integer, which has a range of 0...65535. |
| 6. | Write a line of code which will initialize the char variable FirstChar to the value 'x'. | char FirstChar = 'x'; Or Char FirstChar = 'x'; Note: The first declaration style is the usual way to initialize a char. |
| 7. | Run the following program and explain its output. | using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            char char01 = (char)100;
            Console.WriteLine(char01);
            Console.ReadKey();
        }
    }
}
Output: The program will output the following: d
The reason why we can cast an integer to a char is because every character has been mapped to a numerical equivalent in Unicode and its various encoding schemes. In this example, we see that the value 100 maps to the character d.
The reader is urged to review the Unicode UTF-16 character encodings for the first 127 characters and to compare these values to the 127 values of an ASCII table. |
| 8. | Run the following program and explain its output. | |