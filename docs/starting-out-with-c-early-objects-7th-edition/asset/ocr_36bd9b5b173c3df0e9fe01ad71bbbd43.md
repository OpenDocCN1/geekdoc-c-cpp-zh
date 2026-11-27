notable characteristics. Let's analyze how it works in Program 4-7. First, the relational expression testscore < 60 is tested on line 17.

```
if (testscore < 60)
    grade = 'F';
```

If testscore is less than 60, the letter 'F' is assigned to grade and the rest of the linked if statements are skipped. If testscore is not less than 60, the else part takes over and causes the next if condition to be tested on line 19.

```
if (testscore < 70)
    grade = 'D';
```

The first if statement filtered out all of the grades less than 60, so when this next if statement executes, testscore will have a value of 60 or greater. If testscore is less than 70, the letter 'D' is assigned to grade and the rest of the if/else if statement is ignored. This chain of events continues until one of the conditional expressions is found true or the end of the statement is reached. If none of the conditional expressions is true at the statement immediately following the if/else if statement. This is the cout statement on line 29 that prints the grade.

Figure 4-6 shows the paths that may be taken by the if/else if statement.

# Figure 4-6