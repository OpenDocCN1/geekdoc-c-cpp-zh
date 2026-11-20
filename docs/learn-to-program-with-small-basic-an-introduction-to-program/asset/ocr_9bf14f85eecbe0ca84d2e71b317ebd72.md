```
7 score["Jean"]["Combat"] = 92
8 score["Logan"]["Math"] = 85
9 score["Logan"]["Science"] = 95
10 score["Logan"]["Combat"] = 99
11
12 TextWindow.Write("Enter student name: ")
13 name = TextWindow.Read()
14 sum = score[name]["Math"]
15 sum = sum + score[name]["Science"]
16 sum = sum + score[name]["Combat"]
17 avg = Math.Round(sum / 3)
18 TextWindow.WriteLine(name + " average score = " + avg)
```

# Listing 17-3: Using strings for indices

The program starts by initializing the score matrix with the scores of the three students (lines 2–10). Rows are indexed by students’ names, and columns are indexed by subjects. Figure 17-5 shows a visual representation of the score matrix.

| | Math | Science | Combat |
|---|---|---|---|
| Scott | 92 | 90 | 87 |
| Jean | 85 | 82 | 92 |
| Logan | 85 | 95 | 99 |

# Figure 17-5: The score matrix in Listing 17-3

The program prompts the user to enter a student’s name (line 12) and assigns the input to the name variable (line 13). It then pulls that student’s Math score into the sum variable (line 14), adds the student’s Science score to sum (line 15), and adds the student’s Combat score (line 16). Finally, the program computes the average score (line 17) and displays it (line 18).

Here is the output from a sample run:

```
Enter student name: scott
scott average score = 90
```

The string index is case insensitive, which is why the program works when we entered scott with a lowercase s. What do you think the output will be if you enter an invalid student name? Run the program to check your answer.