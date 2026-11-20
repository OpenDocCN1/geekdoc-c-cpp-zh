```
cout << "Enter the second Fibonacci number: ";
cin >> secondFibNum;
cout << endl;

cout << "Enter the position of the desired Fibonacci number: ";
cin >> nth;
cout << endl;

cout << "The Fibonacci number at position " << nth
<< " is: " << rFibNum(firstFibNum, secondFibNum, nth)
<< endl;

return 0;
}
```

```
int rFibNum(int a, int b, int n)
{
   if (n == 1)
       return a;
   else if (n == 2)
       return b;
   else
       return rFibNum(a, b, n - 1) + rFibNum(a, b, n - 2);
}
```

Sample Runs: In these sample runs, the user input is shaded.

# Sample Run 1

```
Enter the first Fibonacci number: 2
Enter the second Fibonacci number: 5
Enter the position of the desired Fibonacci number: 6
The Fibonacci number at position 6 is: 31
```

# Sample Run 2

```
Enter the first Fibonacci number: 12
Enter the second Fibonacci number: 18
Enter the position of the desired Fibonacci number: 15
The Fibonacci number at position 15 is: 9582
```