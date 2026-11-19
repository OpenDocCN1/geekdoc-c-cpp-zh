```
Enter a string s1: abcd [Enter]
Enter a string s2: aecaten [Enter]
The common characters are ac
```

```
Enter a string s1: abcd [Enter]
Enter a string s2: efg [Enter]
No common characters
```

** 10.3 (Bioinformatics: find genes) Biologists use a sequence of letters A, C, T, and G to model a *gene*. A *gene* is a substr of a genome that starts after a tripet ATG and ends before a tripet TAG, TAA, or TGA. Furthermore, the length of a gene string is a multiple of 3 and the gene does not contain any of the triplets ATG, TAG, TAA, and TGA. Write a program that prompts the user to enter a genome and displays all genes in the genome. If no gene is found in the input sequence, displays no gene. Here are the sample runs:**

```
Enter a genome string: TTATGTTTTAAGGATCGGCCGTTAGTTT [Enter]
TTT
GGGTCGT
```

```
Enter a genome string: TGTGTGTATAT [Enter]
no gene is found
```

**10.4 (Sort characters in a string)** Write a function that returns a sorted string using the following header: `string sort(string& s)` Write a test program that prompts the user to enter a string and displays the new sorted string. Here is a sample run of the program:

```
Enter a string s: silent [Enter]
The sorted string is eilnst
```

* 10.5 (Check palindrome) Write the following function to check whether a string is a palindrome assuming letters are case-insensitive: `bool isPalindrome(const string& s)` Write a test program that reads a string and displays whether it is a palindrome. Here are some sample runs:

```
Enter a string s: AbA [Enter]
Aba is a palindrome
```

```
Enter a string s: AcBa [Enter]
Acba is not a palindrome
```