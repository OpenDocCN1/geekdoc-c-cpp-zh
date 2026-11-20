
Let's now search for 22, that is, searchItem = 22. Before the while loop executes, first = 0, last = 11, and found = false. In the following, as before, we trace the execution of the while loop, showing the values of first, last, and mid, and the number of key comparisons during each iteration:

| Iteration | first | last | mid | list[mid] | Number of key comparisons |
|---|---|---|---|---|---|
| 1 | 0 | 11 | 5 | 39 | 2 |
| 2 | 0 | 4 | 2 | 19 | 2 |
| 3 | 3 | 4 | 3 | 25 | 2 |
| 4 | 3 | 2 | | the loop stops (because first > last) unsuccessful search | |

This is an unsuccessful search. The total number of key comparisons is 6.

From these tracings of the binary search algorithm, you can see that every time you go through the loop, you cut the size of the sublist by half. That is, the size of the sublist you search the next time through the loop is half the size of the previous sublist.

## PERFORMANCE OF THE BINARY SEARCH

Suppose that L is a sorted list of size 1024 and we want to determine if an item x is in L. From the binary search algorithm, it follows that every iteration of the while loop cuts the size of the search list by half. (For example, see Figures 14-13 and 14-14.) Because 1024 = 2^10, the while loop will have, at most, 11 iterations to determine whether x is in L. (Note that the symbol ≈ means approximately equal to.) Because every iteration of the while loop makes two item (key) comparisons, that is, x is compared twice with the elements of L, the binary search will make, at most, 22 comparisons to determine whether x is in L. On the other hand, recall that a sequential search on average will make 512 comparisons to determine whether x is in L.

To better understand how fast binary search is compared to sequential search, suppose that L is of size 1048576. Because 1048576 = 2^20, it follows that the while loop in binary search will have at most 21 iterations to determine whether an element is in L. Every iteration of the while loop makes two key (that is, item) comparisons. Therefore, to determine whether an element is in L, binary search makes at most 42 item comparisons. On the other hand, on average, a sequential search will make 524,288 key (item) comparisons to determine whether an element is in L. (Because a telephone book is in alphabetical order, it can be searched using a binary search. For example, to search for “Smith,” you open the telephone book in the middle to start the search.)

In general, if L is a sorted list of size n, to determine whether an element is in L, the binary search makes at most 2log2n + 2 key (item) comparisons.

## PROGRAMMING EXAMPLE: Election Results

The election for president of the student council of your local university is about to be held. To ensure confidentiality, the election committee chair wants to computerize the voting. The chair is looking for someone to write a program to process the data and report the winner. Let's write a program to help the chair of the election committee.

The university has four major colleges, and each college has several departments. For election purposes, the four colleges are labeled Region 1, Region 2, Region 3, and Region 4. Each department in each college holds its own voting and directly reports the votes received by each candidate to the election committee. The voting is reported in the form:

```
candidate_name region# number_of_votes_for_this_candidate
```

The election committee wants the output in the following tabular form:

```
-------------Election Results-------------
```

| Candidate Name | Region1 | Region2 | Region3 | Region4 | Total |
|---|---|---|---|---|---|
| Ashley | 23 | 89 | 0 | 160 | 272 |
| Danny | 25 | 71 | 89 | 97 | 282 |
| Donald | 110 | 158 | 0 | 0 | 268 |

```
..
..
Winner: ???, Votes Received: ???
Total votes polled: ???
```

The names of the candidates in the output must be in alphabetical order.

For this program, we assume that six candidates are running for student council president. This program can be enhanced to any number of candidates. Also, we assume that no two candidates receive the same number of votes, that is, there is no tie. We will leave as an exercise for you to modify the program so that if more than one candidate receives the maximum number of votes, then the program outputs the names of all such candidates.

The data is provided in two files. One file, candData.txt, consists of the names of the candidates. The names of the candidates in the file are in no particular order. In the second file, voteData.txt, each line consists of the voting results in the following form:

```
candidateName regionNumber numberOfVotesForTheCandidate
```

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

![](img/385f0ac1812333f7bf8ea10e955cbe13_959_0.png)

The data in the first row of these three arrays correspond to the candidate whose name is stored in the first row of the array candidatesName, and so on. In the voting-by-region array, column 1 corresponds to Region 1, column 2 corresponds to Region 2, and so on. Recall that, in Java, an array index starts at 0. Therefore, if the name of this array in the program is java, votesByRegion[0] refers to the first column and thus Region 1, and so on.

For easy reference, for the remainder of this discussion, assume that in the program we are writing, the name of the candidates' name array is candidatesName, the name of the voting-by-region array is votesByRegion, and the name of the array containing the total votes is totalVotes.

The first thing we must do in this program is read the candidates' names from the input file candData.txt into the array candidatesName. Once the candidates' names are stored in the array candidatesName, we must sort this array.

Next, we process the voting data. Every entry in the file voteData.txt contains candidateName, regionNumber, and numberOfVotesForTheCandidate. To process this entry, we find the appropriate entry in the array votesByRegion and update this entry by adding numberOfVotesForTheCandidate to this entry. Therefore, it follows that the array votesByRegion must be initialized to zero. Processing the voting data is described in detail later in this section.

After processing the voting data, the next step is to calculate the total votes received by each candidate. This is accomplished by adding the votes received in each region. Therefore, we must initialize the array totalVotes to zero. Finally, we output the results as shown earlier.

This discussion translates into the following algorithm:

- 1. Read the candidates' names into the array candidatesName.
- 2. Sort the array candidatesName.
- 3. Process the voting data.
- 4. Calculate the total votes received by each candidate.
- 5. Output the results as shown earlier.

Note that the arrays votesByRegion and totalVotes are automatically initialized when they are created. Because the input data is provided in two separate files, in this program, we must open two input files in the method main.

To implement the preceding five steps, the program consists of several methods, which are described next.

This method reads the data from the input file candData.txt and fills the array candidatesName. The input file is opened in the method main. Note that this method has two parameters: a parameter corresponding to the input file and
