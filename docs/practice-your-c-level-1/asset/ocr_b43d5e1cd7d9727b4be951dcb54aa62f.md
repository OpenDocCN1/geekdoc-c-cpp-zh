# Chapter 6. Conditional Processing

A key part of any computer language is the ability to direct the execution (or not) of specific sections/blocks of code based on the result of boolean conditions. This chapter exercises your skill in using conditional processing to direct the execution of specific blocks of code by using the conditional processing statements if, if/else, else as well as the switch and goto statements.

| Conditional Operators: if and if/else |
| --- |
| 1. I have two integer variables, x and y, with values 5 and 7 respectively. Compare the two values and on comparison print a statement that states which is greater. Use only if conditions to do the comparisons. |
| using System; |
| class Program |
| { |
| static void Main(string[] args) |
| { |
| bool b01; |
| bool b02; |
| int x = 5; |
| int y = 7; |
| b01 = x > y; |
| b02 = x < y; |
| if (b01 == true) |
| { |
| Console.WriteLine("{0} is greater than {1}", x, y); |
| } |
| if (b02 == true) |
| { |
| Console.WriteLine("{0} is greater than {1}", y, x); |
| } |
| Console.ReadKey(); |
| } |
| } |
| OR |
| using System; |
| class Program |
| { |
| static void Main(string[] args) |
| { |
| int x=5; |
| int y=7; |
| if (x > y) |
| { |
| Console.WriteLine("{0} is greater than {1}",x,y); |
| } |
| if (y > x) |
| { |
| Console.WriteLine("{0} is greater than {1}",y,x); |
| } |
| Console.ReadKey(); |
| } |
| } |
| Notes: On comparing the two solutions, it should be observed that the boolean variables b01 and b02 are not required, as the statement (x > y) or the statement (y > x) is a self-contained statement that returns a boolean result of true or false. The statement if(<whatever>) really means "if(<whatever is in this bracket is true>), then run the commands in the braces following the if". |
| 2. I have two floating point variables, x and y, with values 5.77 and 7.83 respectively. Compare the two values and if they are equal state so, otherwise state that they are not equal. Use an if/else construct. |
| using System; |
| namespace PracticeYourCSharp |
| { |
| class Program |
| { |
| static void Main(string[] args) |
| { |
| float x = 5.77f; |
| float y = 7.83f; |
| if (x == y) |
| { |