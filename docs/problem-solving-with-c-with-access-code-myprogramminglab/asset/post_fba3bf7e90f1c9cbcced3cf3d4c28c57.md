
The indexed expression is evaluated in order to determine exactly which indexed variable is given as the argument.

Display 7.3 contains an example of indexed variables used as function arguments. The program shown gives five additional vacation days to each of three employees in a small business. The program is extremely simple, but it does illustrate how indexed variables are used as arguments to functions. Notice the function adjust_days. This function has a formal parameter called old_days that is of type int. In the main body of the program, this function is called with the argument vacation[number] for various values of number. Notice that there was nothing special about the formal parameter old_days. It is just an ordinary formal parameter of type int, which is the base type of the array vacation. In Display 7.3 the indexed variables are call-by-value arguments. The same remarks apply to call-by-reference arguments. An indexed variable can be a call-by-value argument or a call-by-reference argument.

## DISPLAY 7.3 Indexed Variable as an Argument (part 1 of 2)

```
1 //Illustrates the use of an indexed variable as an argument.
2 //Adds 5 to each employee's allowed number of vacation days.
3 #include <iostream>
4 const int NUMBER_OF_EMPLOYEES = 3;
5
6 int adjust_days(int old_days);
7 //Returns old_days plus 5.
8
9 int main( )
10 {
11 using namespace std;
12 int vacation[NUMBER_OF_EMPLOYEES], number;
13 cout << "Enter allowed vacation days for employees 1"
14 << " through " << NUMBER_OF_EMPLOYEES << ":\n";
15 for (number = 1; number <= NUMBER_OF_EMPLOYEES; number++)
16 cin >> vacation[number - 1];
17 for (number = 0; number < NUMBER_OF_EMPLOYEES; number++)
18 vacation[number] = adjust_days(vacation[number]);
19 cout << "The revised number of vacation days are:\n";
20 for (number = 1; number <= NUMBER_OF_EMPLOYEES; number++)
21 cout << "Employee number " << number
22 << " vacation days = " << vacation[number-1] << endl;
23 return 0;
24 }
25
26 int adjust_days(int old_days)
27 {
28 return (old_days + 5);
29 }
```

## DISPLAY 7.3 Indexed Variable as an Argument (part 2 of 2)

### Sample Dialogue

```
Enter allowed vacation days for employees 1 through 3:
10 20 5
The revised number of vacation days are:
Employee number 1 vacation days = 15
Employee number 2 vacation days = 25
Employee number 3 vacation days = 10
```

## SELF-TEST EXERCISES

11. Consider the following function definition:

```
void tripier(int& n)
{
 n = 3*n;
}
```

Which of the following are acceptable function calls?

- int a[3] = {4, 5, 6}, number = 2;
- tripier(number);
- tripier(a[2]);
- tripier(a[3]);
- tripier(a[number]);
- tripier(a);

12. What (if anything) is wrong with the following code? The definition of tripier is given in Self-Test Exercise 11.

```
int b[5] = {1, 2, 3, 4, 5};
for (int i = 1; i <= 5; i++)
 tripier(b[i]);
```

## Entire Arrays as Function Arguments

A function can have a formal parameter for an entire array so that when the function is called, the argument that is plugged in for this formal parameter is an entire array. However, a formal parameter for an entire array is neither a call-by-value parameter nor a call-by-reference parameter; it is a new kind of formal parameter referred to as an array parameter. Let's start with an example.

![](img/298fcbdcc3d8829b3c53e1cb0b8e9bd9_416_0.png)

The function defined in Display 7.4 has one array parameter, a, which will be replaced by an entire array when the function is called. It also has one ordinary call-by-value parameter (size) that is assumed to be an integer value equal to the size of the array. This function fills its array argument (that is, fills all the array's indexed variables) with values typed in from the keyboard, and then the function outputs a message to the screen telling the index of the last array index used.

The formal parameter int a[] is an array parameter. The square brackets, with no index expression inside, are what C++ uses to indicate an array parameter. An array parameter is not quite a call-by-reference parameter, but for most practical purposes it behaves very much like a call-by-reference parameter. Let's go through this example in detail to see how an array argument works in this case. (An array argument is, of course, an array that is plugged in for an array parameter, such as a [ ].)

When the function fill_up is called it must have two arguments: The first gives an array of integers, and the second should give the declared size of the array. For example, the following is an acceptable function call:

```
int score[5], number_of_scores = 5;
fill_up(score, number_of_scores);
```

This call to fill_up will fill the array score with five integers typed in at the keyboard. Notice that the formal parameter a[] (which is used in the function declaration and the heading of the function definition) is given with square brackets, but no index expression. (You may insert a number inside the square brackets for an array parameter, but the compiler will simply ignore the number, so we do not use such numbers in this book.) On the other hand, the argument given in the function call (score in this example) is given without any square brackets or any index expression. What happens to the array argument score in this function call? Very loosely speaking, the argument score is pushed in for the formal parameter a in the body of the function, and then the function body is executed. Thus, the function call

```
fill_up(score, number_of_scores);
```

is equivalent to the following code:

```
{
    using namespace std;
    size = 5;      // 5 is the value of
                   // number_of_scores
    cout << "Enter " << size << " numbers:\n";
    for (int i = 0; i < size; i++)
        cin >> score[i];
    size--;
    cout << "The last array index used is " << size << endl;
}
```

The formal parameter a is a different kind of parameter from the ones we have seen before now. The formal parameter a is merely a placeholder for the argument score. When the function fill_up is called with score as the argument, the computer behaves as if a were replaced with the corresponding argument score. When an array is used as an argument in a function call, any action that is performed on the array parameter is performed on the array argument, so the values of the indexed variables of the array argument can be changed by the function. If the formal parameter in the function body is changed (for example, with a cin statement), then the array argument will be changed.

So far it looks like an array parameter is simply a call-by-reference parameter for an array. That is close to being true, but an array parameter is slightly different from a call-by-reference parameter. To help explain the difference, let's review some details about arrays.

Recall that an array is stored as a contiguous chunk of memory. For example, consider the following declaration for the array score:

```
int score[5];
```

When you declare this array, the computer reserves enough memory to hold five variables of type int, which are stored one after the other in the computer's memory. The computer does not remember the addresses of each of these five indexed variables, it remembers only the address of indexed variable score[0]. For example, when your program needs score[3], the computer calculates the address of score[3] from the address of score[0]. The computer knows that score[3] is located three int variables past score[0]. Thus, to obtain the address of score[3], the computer takes the address of score[0] and adds a number that represents the amount of memory used by three int variables; the result is the address of score[3].
