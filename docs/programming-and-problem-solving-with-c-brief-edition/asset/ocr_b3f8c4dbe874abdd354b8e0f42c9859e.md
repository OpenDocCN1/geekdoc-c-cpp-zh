# Favorite Rock Group

PROBLEM: At a small college, four campus rock groups have organized a fundraising project, which will feature a play-off among the groups. Each student gets to vote for his or her favorite band, and there are two prizes: The best group gets a prize and the class with the best participation rate gets a prize.

INPUT: An arbitrary number of votes in a file voteFile, with each vote represented as a pair of numbers: a class number (1 through 4) and a rock group number (1 through 4); group names, entered from the keyboard (to be used for printing the output).

OUTPUT: The following three items, written to a file reportFile: a tabular report showing how many votes each rock group received in each class, the total number of votes for each rock group, and the total number of votes cast by each class.

DISCUSSION: The data consists of a pair of numbers for each vote. The first number is the class number; the second number is the rock group number.

If we were doing the analysis by hand, our first task would be to go through the data, counting how many people in each class voted for each group. We would probably create a table with classes down the side and rock groups across the top. Each vote would be recorded as a hash mark in the appropriate row and column (see FIGURE 11.22).

When all of the votes have been recorded, a sum of each column tells us how many votes each group received. A sum of each row tells us how many people voted in each class.

As is so often the case, we can use this by-hand algorithm directly in our program. We can create a two-dimensional array in which each component is a counter for the number of votes for a particular group in each class; for example, the value indexed by [2] [1] would be the counter for the votes in class 2 (sophomore) for group 1. Well, not quite: C++ arrays are indexed beginning at 0, so the correct array component would be indexed by [1] [0]. When we input a class number and a group number, we must remember to subtract 1 from each value before indexing into the array. Likewise, we must add 1 to an array index that represents a class number or group number before printing it out.

DATA STRUCTURES: A two-dimensional array named votes, where the rows represent classes and the columns represent rock groups.

A one-dimensional array of strings containing the names of the groups, to be used for printing (see FIGURE 11.23).

In our discussion, we have used the word “class” to represent a status of freshman, sophomore, junior, or senior. Now we need to be careful. We cannot use the word “class” in our program because it is a reserved word (as we see in the next chapter). Let’s make the switch here and use the word “level” instead. In the design that follows, we use the named constants NUM_LEVELS and NUM_ROCK_GROUPS in place of the literal constants 4 and 4, respectively.

| | Group 1 | Group 2 | Group 3 | Group 4 |
|---|---|---|---|---|
| Class 1 | |||| / | // | |||| |||| / | |||| / |
| Class 2 | |||| |||| / | // | |||| / | // |
| Class 3 | / | |||| |||| | |||| |||| |||| / | // |
| Class 4 | |||| / | |||| |||| | |||| |||| |||| / | // |

**FIGURE 11.22 Vote-Counting Table**