# Program 5-2 (continued)

```
int main()
{
   int num = 4;

   cout << num << endl; // Displays 4
   cout << num++ << endl; // Displays 4, then adds 1 to num
   cout << num << endl; // Displays 5
   cout << ++num << endl; // Add 1 to num, then displays 6
   cout << endl; // Displays a blank line

   cout << num << endl; // Displays 6
   cout << --num << endl; // Displays 6, then subtracts 1 from num
   cout << num << endl; // Displays 5
   cout << --num << endl; // Subtracts 1 from num, then displays 4

   return 0;
}
```

# Program Output

```
4
4
5
6
6
6
5
4
```

Let's analyze the statements in this program. In line 8, num is initialized with the value 4, so the cout statement in line 10 displays 4. Then, line 11 sends the expression num++ to cout. Because the ++ operator is used in postfix mode, the value 4 is first sent to cout, and then 1 is added to num, making its value 5.

When line 12 executes, num will hold the value 5, so 5 is displayed. Then, line 13 sends the expression ++num to cout. Because the ++ operator is used in prefix mode, 1 is first added to num (making it 6), and then the value 6 is sent to cout. This same sequence of events happens in lines 16 through 19, except the -- operator is used.

For another example, look at the following code:

```
int x = 1;
int y;
y = x++; // Postfix increment
```

The first statement defines the variable x (initialized with the value 1) and the second statement defines the variable y. The third does two things:

+   - It assigns the value of x to the variable y.
+   - The variable x is incremented.

The value that will be stored in y depends on when the increment takes place. Because the ++ operator is used in postfix mode, it acts after the assignment takes place. So, this code