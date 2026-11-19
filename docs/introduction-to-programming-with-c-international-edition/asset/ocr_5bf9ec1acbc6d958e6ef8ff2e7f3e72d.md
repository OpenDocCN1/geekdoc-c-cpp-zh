# *13.5 (Baby name popularity ranking)

The popularity ranking of baby names from years 2001 to 2010 are downloaded from www.ssa.gov/oact/babynames and stored in files named Babynameranking2001.txt, Babynameranking2002.txt, ... , and Babynameranking2010.txt. Each file contains one thousand lines. Each line contains a ranking, a boy's name, number for the boy's name, a girl's name, and the number for the girl's name. For example, the first two lines in the file Babynameranking2010.txt are as follows:

| 1 | Jacob | 21,875 | Isabella | 22,731 |
| 2 | Ethan | 17,866 | Sophia | 20,477 |

So, the boy's name Jacob and girl's name Isabella are ranked #1 and the boy's name Ethan and girl's name Sophia are ranked #22,1875 boys are named Jacob and 22,731 girls are named Isabella. Write a program that prompts the user to enter the year, the gender, and a name, and displays the ranking of the name for the year. Here is a sample run:

```
Enter the year: 2010 [Enter]
Enter the gender: M [Enter]
Enter the name: Javier [Enter]
Javier is ranked #190 in year 2010
```

```
Enter the year: 2010 [Enter]
Enter the gender: F [Enter]
Enter the name: ABC [Enter]
The name ABC is not ranked in year 2010
```

# *13.6 (Name for both genders)

Write a program that prompts the user to enter one of the file names described in Programming Exercise 13.5 and displays the names that are used for both genders in the file. Here is a sample run:

```
Enter a file name for baby name ranking: Babynameranking2001.txt [Enter]
69 names used for both genders
They are Tyler Ryan Christian ...
```

# *13.7 (Sort names without duplicates)

Write a program that reads the names from the 10 files described in Programming Exercise 13.5, sorts all names (boy and girl names together, duplicates removed), and stores the sorted names in one file, 10 per line.

# *13.8 (Sort names with duplicates)

Write a program that reads the names from the 10 files described in Programming Exercise 13.5, sorts all names (boy and girl names together, duplicates allowed), and stores the sorted names in one file, 10 per line.

# *13.9 (Cumulative ranking)

Write a program that obtains the cumulative ranking for the names in the 10 years using the data from the 10 files described in Programming Exercise 13.5. Your program should display the cumulative ranking for boy's names and girl's names separately. For each name, display its ranking, name, and its cumulative count.

# *13.10 (Remove ranking)

Write a program that prompts the user to enter one of the file names described in Programming Exercise 13.5, reads the data from the file, and stores the data in a new file without the rankings. The new file is the same as the original file except that it does not have the ranking for each row. The new file is named as the input file with the extension .new.