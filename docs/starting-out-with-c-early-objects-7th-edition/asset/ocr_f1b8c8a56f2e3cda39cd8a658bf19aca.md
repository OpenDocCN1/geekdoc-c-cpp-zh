```
Loop 1000 times
possible selections
1 in 6 ways
// Number of different
// Only 1 of them can "win"
// Probability of winning
```

# Detailed Pseudocode for Each Module

In a modular program, a separate pseudocode routine should be created to capture the logic of each function. Here is the pseudocode for each function in the Little Lotto program.

# main

```
Display information on what the program does
Call getLotteryInfo // Place value in pickFrom and numPick variables
Call computeWays // Returns number of ways numbers can be selected
Display the results // Output in the easy variable
Display pause and 1 // ways
End main
```

# getLotteryInfo

```
// Places inputs in reference variables
Input pickFrom
While numPick < 1 or numPick > 12
Display an error message
End while
Input numPick
While numPick < 1 or numPick > pickFrom
Display an error message
End while
Input pickFrom
End while
End getLotteryInfo
```

# computeWays

```
// Receives pickFrom as n and numPick as k
Call factorial 3 times to get information for its calculations
Return
factorial(n) / (factorial(n-k) * factorial(k))
End computeWays
```

# factorial

```
// Receives number whose factorial is to be calculated
factorial = 1
Loop for count = number down to 1
factorial = factorial * count
End loop
Return factorial
End factorial
```

# The Program