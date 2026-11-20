The zero-based numbering of array elements can be confusing—an array with three elements
has elements numbered 0, 1, and 2 (not 1, 2, and 3).

The WeightGoals program in Listing 7.1 uses an array to calculate weight-loss milestones for a
dieting person. The array holds floating-point values that represent progress of 10%, 25%, 50%,
and 75% toward the dieter’s goal weight.

# LISTING 7.1 The Full Text of WeightGoals.cpp

```
1: #include <iostream>
2:
3: int main()
4: {
5:    float goal[4];
6:   
7:   goal[0] = 0.9;
8:   goal[1] = 0.75;
9:   goal[2] = 0.5;
10:  goal[3] = 0.25;
11: 
12:  float weight, target;
13: 
14:  std::cout << "Enter current weight: ";
15:  std::cin >> weight;
16: 
17:  std::cout << "\nEnter goal weight: ";
18:  std::cin >> target;
19: 
20:  std::cout << std::endl;
21: 
22:  for (int i = 0; i < 4; i++)
23:  {
24:     float loss = (weight - target) * goal[i];
25:  
26:     std::cout << "Goal " << i << ": " << " ";
27:  
28:     std::cout << target + loss << std::endl;
29:  }
30:  
31:  return 0;
32: }
```

This program asks a user’s current weight and goal weight, and then displays four intermediate
weight milestones:

Enter current weight: 265

Enter goal weight: 220

Goal 0: 260.5
Goal 1: 253.75
Goal 2: 242.5
Goal 3: 231.25