```
Program 11
(continued)
70      pivotIndex++;
71      swap(set[pivotIndex], set[scan]);
72   }
73   }
74   swap(set[start], set[pivotIndex]);
75   return pivotIndex;
76 }
77
78 //**********************************************************
79 // swap simply exchanges the contents of *
80 // value1 and value2. *
81 //**********************************************************
82
83 void swap(int &value1, int &value2)
84 {
85    int temp = value1;
86
87    value1 = value2;
88    value2 = temp;
89 }
```

```
Program Output
7 3 9 2 0 1 8 4 6 5
0 1 2 3 4 5 6 7 8 9
```

# Exhaustive Algorithms

CONCEPT: An exhaustive algorithm is one that finds a best combination of items by looking at all the possible combinations.

Recursion is helpful if you need to examine many possible combinations and identify the best combination. For example, consider all the different ways you can make change for $1.00 using our system of coins:

+   1 dollar piece, or
+   2 fifty-cent pieces, or
+   4 quarters, or
+   1 fifty-cent piece and 2 quarters, or
+   3 quarters, 2 dimes, and 1 nickel, or
+   ... there are many more possibilities.

Although there are many ways to make change for $1.00, some ways are better than others. For example, you would probably rather give a single dollar piece instead of 100 pennies.

An algorithm that looks at all the possible combinations of items in order to find the best combination of items is called an exhaustive algorithm. Program 12 presents a recursive function that exhaustively tries all the possible combinations of coins. The program then displays the total number of combinations that can be used to make the specified change and the best combination of coins.