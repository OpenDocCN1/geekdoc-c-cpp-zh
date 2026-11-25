This statement assigns a value to the last:

```
peaks[24] = 7804;
```

The number of an array element also is called its subscript.

The zero-based numbering of array elements can be confusing—an array with three elements has elements numbered 0, 1, and 2 (not 1, 2, and 3).

The WeightGoals program in Listing 7.1 uses an array to calculate weight-loss milestones for a dieting person. The array holds floating-point values that represent progress of 10%, 25%, 50%, and 75% toward the dieter's goal weight.

# LISTING 7.1 The Full Text of WeightGoals.cpp

```
1: #include <iostream>
2:
3: int main()
4: {
5: float goal[4];
6: goal[0] = 0.9;
7: goal[1] = 0.75;
8: goal[2] = 0.5;
9: goal[3] = 0.25;
10: float weight, target;
11:
12: std::cout << "Enter current weight: ";
13: std::cin >> weight;
14: std::cout << "Enter your goal weight: ";
15: std::cin >> target;
16:
17: std::cout << "\n";
18: for (int i = 0; i < 4; i++)
19: {
20: float loss = (weight - target) * goal[i];
21: std::cout << "Goal " << i << ": ";
22: std::cout << weight - loss << "\n";
23: }
24:
25: return 0;
26: }
```

This program asks a user's current weight and goal weight, and then displays four intermediate weight milestones:

```
Enter current weight: 289
Enter goal weight: 225
Goal 0: 282.6
Goal 1: 273
Goal 2: 257
Goal 3: 241
```