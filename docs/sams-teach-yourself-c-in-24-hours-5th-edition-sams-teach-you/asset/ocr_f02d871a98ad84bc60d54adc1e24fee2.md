# LISTING 12.7 Continued

```
8: short error;
9:
10: std::cout << "Enter a number (0 - 20): ";
11: std::cin >> number;
12:
13: error = factor(number, &squared, &cubed);
14:
15: if (!error)
16: {
17: std::cout << "number: " << number << "\n";
18: std::cout << "square: " << squared << "\n";
19: std::cout << "cubed: " << cubed << "\n";
20: }
21: else
22: std::cout << "Error encountered!\n";
23: return 0;
24: }
25:
26: short factor(int n, int *pSquared, int *pCubed)
27: {
28: short value = 0;
29: if (n > 20)
30: {
31: value = 1;
32: }
33: else
34: {
35: *pSquared = n*n;
36: *pCubed = n*n*n;
37: value = 0;
38: }
39: return value;
40: }
```

The Return Pointer program produces the following output:

Enter a number (0-20): 3
number: 3
square: 9
cubed: 27

On line 7, number, squared, and cubed are defined as int. number is assigned a value based on user input. This number and the addresses of squared and cubed are passed to the function factor().

factor() examines the first parameter, which is passed by value. If it is greater than 20 (the maximum value this function can handle), it sets its value to a simple error value. Note that the return value from factor() is reserved for either this error value or the value 0, indicating all went well. The function returns this value on line 39.

The actual values needed by users calling the function, the square and cube of number, are returned not through the return mechanism, but rather by changing the values directly using the pointers that were passed into the function.