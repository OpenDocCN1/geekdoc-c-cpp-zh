in its absence, when no match is found, the program will come out of the switch statement without any action.

The case statements need not be in any specified order. The default can be on top before case 0 and the case can occur in any order. The program is made to execute as long as you want, by the do statement. If do is absent then the program will be executed only once. The do...while is necessary to make it an iterative program.

Every switch statement, therefore, contains a condition in the form of an expression. The expression could also be a single variable, as in this case. The expression will be evaluated at the time of program execution and must be an integer. Then depending on the value it goes to a case label which is like a label in a goto statement. The label should match the value of the expression.

Unless the program is made to exit by statements such as break after executing the group of statements corresponding to a particular case, the program will execute all statements in the program from then on. This should be noted. Therefore, the programmer has to specify where to end. In the case of if...else, as also in the case of switch, where to begin and where to end is clear. The program starts at the beginning of the case that meets the condition, but ends at the bottom of the switch, unless otherwise specified. It also executes the statements following default. It will of course not bother about the key words. That is the reason for using the break statement, since we do not want the program to execute irrelevant statements.

It is a good programming practice to include a break statement after default as well. If not is done at the inception, at a later stage when more case statements are added after default, its absence leads to problems. Whenever default is executed, all statements following it, even if they belong to some other case, will also be executed if break is not included after default.

Now the program can be extended to print the value of the numbers up to 99 in words. This makes it more complicated since the words are unique up to nineteen. A program is given below for achieving the task. This is made to loop using do...while.

```
/*Example E7x14
to print OUT in words the value
of a number typed in the range 1-99*/
#include <stdio.h>
#include<conio.h>
int main()
{
 int num,m,ch='y';
 do
 {
 printf("Type a number 1 to 99\n");
 scanf("%d",&num);
 if ( (num >0) && (num <100) )
 /*only if the number is within the valid range 0 to 99 the
 following will be executed*/
 {
 if (num >= 20)
 {

```