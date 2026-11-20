That is, each line in the file `voteData.txt` consists of the candidate's name, region number, and the votes received by the candidate in this region. There is one entry per line. For example, the input file containing the voting data looks like:

```
Mia 2 34
Mickey 1 56
Donald 2 56
Mia 1 78
Danny 8 29
Ashley 4 78
.
.
.
```

The first line indicates that Mia received 34 votes from region 2.

**Input:** Two files, one containing the candidates' names and the other containing the voting data, as described previously.

**Output:** The election results in a tabular form, as described previously, and the winner.

Looking at the output, it is clear that the program must organize the voting data by regions. The program must also calculate the total votes received by each candidate and the total votes polled for the election. Further, the names of the candidates must appear in alphabetical order.

Because the data type of a candidate's name (which is a string) and the data type of the number of votes (which is an integer) are different, we need separate arrays—one to hold the candidates' names and the other to hold the voting data. The array to hold the names of the candidates is a one-dimensional array, and each element of this array is a string. Instead of using one two-dimensional array to hold the voting data, we will use a two-dimensional array to hold the next four columns of the output, that is, the regional voting data, and we will use a one-dimensional array to hold the total votes received by each candidate. These three arrays are parallel arrays (see Figure 14-16).

![](bbox=[0.2, 0.71, 0.89, 0.92])