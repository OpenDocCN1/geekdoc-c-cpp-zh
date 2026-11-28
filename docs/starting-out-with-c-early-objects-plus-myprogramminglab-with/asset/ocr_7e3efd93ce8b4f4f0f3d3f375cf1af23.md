# Program 8-13 (continued)

```
Here is the gross pay for each employee:
Employee #1: $ 97.50
Employee #2: $ 129.30
Employee #3: $ 210.00
Employee #4: $ 750.00
Employee #5: $ 626.00
```

Notice in the loops that the same subscript is used to access both arrays. That's because the data for a particular employee is stored in the same relative position in each array. For example, the hours worked by employee #1 are stored in hours[0], and the same employee's pay rate is stored in payRate[0]. The subscript relates the data in both arrays. This concept is illustrated in Figure 8-12.

# Figure 8-12

![](bbox=[0.255, 0.395, 0.745, 0.575])

# Checkpoint

+   8.8 Define the following arrays:
+   A) ages, a 10-element array of ints initialized with the values 5, 7, 9, 14, 15, 17, 18, 19, 21, and 23
+   B) temps, a 7-element array of doubles initialized with the values 14.7, 16.3, 18.43, 21.09, 17.9, 18.76, and 26.7
+   C) alpha, an 8-element array of chars initialized with the values 'J', 'B', 'L', 'A', 'z', '$', 'H', and 'M'

+   8.9 Indicate if each of the following array definitions is valid or invalid. (If a definition is invalid, explain why.)
+   A) int numbers[10] = { 0, 0, 1, 0, 0, 1, 0, 0, 1, };
+   B) int matrix[5] = {1, 2, 3, 4, 5, 6, 7};
+   C) double radi[10] = {3.2, 4.7};
+   D) int table[7] = {2, , , 27, , 45, 39};
+   E) char codes[] = {'A', 'X', '!', '2', 's'};
+   F) int blanks[];
+   G) string suit[4] = {"Clubs", "Diamonds", "Hearts", "Spades"};