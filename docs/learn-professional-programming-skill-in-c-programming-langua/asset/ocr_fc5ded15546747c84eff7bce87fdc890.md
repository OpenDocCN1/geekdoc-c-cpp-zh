The above program shows that for each step of the outer loop the entire inner loop is completely executed.

# The break Statement

This statement is used to stop or terminate execution of the currently running loop or the switch statement at any point. When a program is executing and during execution the program control reaches to the break statement then the break statement stops execution of the currently running loop or switch statement and jumps to the next block or next statement of the program. The break statement is normally used with the conditional statements. When a specified condition becomes true then break statement stops or terminates execution of the currently running loop or switch statement and jumps to the next block or next statement of the program. In case of nested loops and nested switch statements it terminates execution of the innermost loop or the innermost switch statement. Following is the programming example of break statement:

# Program # 19

| Write a program that demonstrates the function of break statement. |
| :--- |
| #include<iostream> |
| #include<conio.h> |
| using namespace std; |
| int main() |
| { |
| int ; |
| for(x = 1; x <= 10; i++) |
| { |
| if(x == 5) |
| break; |
| else |
| cout<<x ; |
| } |
| getch(); |
| return 0; |
| } |