For example, the program in Display 5.7 is identical to the program in Display 5.4, except that the ampersands were mistakenly omitted from the function swap_values. As a result, the formal parameters variable1 and variable2 are local variables. The argument variables first_num and second_num are never substituted in for variable1 and variable2; variable1 and variable2 are instead initialized to the values of first_num and second_num. Then, the values of variable1 and variable2 are interchanged, but the values of first_num and second_num are left unchanged. The omission of two ampersands has made the program completely wrong, yet it looks almost identical to the correct program and will compile and run without any error messages.

# DISPLAY 5.7 Inadvertent Local Variable

```
1 //Program to demonstrate call-by-reference parameters.
2 #include <iostream>
3 void get_numbers(int& input1, int& input2);
4 //Reads two integers from the keyboard. forgot the & here
5 void swap_values(int variable1, int variable2);
6 //Interchanges the values of variable1 and variable2.
7 void show_results(int output1, int output2);
8 //Shows the values of variable1 and variable2, in that order.
9 int main( )
10 {
11 int first_num, second_num;
12 get_numbers(first_num, second_num);
13 swap_values(first_num, second_num);
14 show_results(first_num, second_num);
15 return 0;
16 }
17 void swap_values(int variable1, int variable2) forgot the & here
18 {
19 int temp;
20 temp = variable1; inadvertent local variables
21 variable1 = variable2;
22 variable2 = temp;
23 }
24 //The definitions of get_numbers and
25 show_results are the same as in Display 5.4.
```

# Sample Dialogue

```
Enter two integers: 5 10
In reverse order the numbers are: 5 10
```