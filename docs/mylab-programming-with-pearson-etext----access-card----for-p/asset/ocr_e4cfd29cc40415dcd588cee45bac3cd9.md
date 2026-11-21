For example, the program in Display 5.7 is identical to the program in Display 5.4, except that the ampersands were mistakenly omitted from the function swap_values. As a result, the formal parameters variable1 and variable2 are local variables. The argument variables first_num and second_num are never substituted in for variable1 and variable2; variable1 and variable2 are instead initialized to the values of first_num and second_num. Then, the values of variable1 and variable2 are interchanged, but the values of first_num and second_num are left unchanged. The omission of two ampersands has made the program completely wrong, yet it looks almost identical to the correct program and will compile and run without any error messages.

# DISPLAY 5.7 Inadvertent Local Variable

```
```cpp
//Program to demonstrate call-by-reference parameters.
#include <iostream>
void get_values(int& input1, int& input2);
//Reads two integers from the keyboard.
void swap_values(int variable1, int variable2); //forgot the & here
//Interchanges the values of variable1 and variable2.
void show_results(int output1, int output2);
//Shows the values of variable1 and variable2, in that order.
int main( )
{
    int first_num, second_num;
    get_numbers(first_num, second_num);
    swap_values(first_num, second_num);
    show_results(first_num, second_num);
    return 0;
}
void swap_values(int variable1, int variable2) //forgot the & here
{
    int temp;
    temp = variable1;
    variable1 = variable2;
    variable2 = temp;
}
//The definitions of get_numbers and
//show_results are the same as in Display 5.4.
```
```

> **Sample Dialogue**
> Enter two integers: 5 10
> In reverse order the numbers are: 5 10