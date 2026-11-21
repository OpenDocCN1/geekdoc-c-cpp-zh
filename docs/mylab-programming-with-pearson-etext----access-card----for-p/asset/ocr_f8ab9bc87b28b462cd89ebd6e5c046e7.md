# SELF-TEST EXERCISES

25. What is the output of the following (when embedded in a complete program)?

```
for (int count = 1; count < 5; count++)
    cout << (2 * count) << " ";
```

26. What is the output of the following (when embedded in a complete program)?

```
for (int n = 10; n > 0; n = n - 2)
{
    cout << "Hello ";
    cout << n << endl;
}
```

27. What is the output of the following (when embedded in a complete program)?

```
for (double sample = 2; sample > 0; sample = sample - 0.5)
    cout << sample << " ";
```

28. For each of the following situations, tell which type of loop (while, do-while, or for) would work best:

+   a. Summing a series, such as 1/2 + 1/3 + 1/4 + 1/5 + ... + 1/10.
+   b. Reading in the list of exam scores for one student.
+   c. Reading in the number of days of sick leave taken by employees in a department.
+   d. Testing a function to see how it performs for different values of its arguments.

29. Rewrite the following loops as for loops.

```
a. int i = 1;
   while (i <= 10)
   {
       if (i < 5 && i != 2)
           cout << 'X';
       i++;
   }
```

```
b. int i = 1;
   while (i <= 10)
```