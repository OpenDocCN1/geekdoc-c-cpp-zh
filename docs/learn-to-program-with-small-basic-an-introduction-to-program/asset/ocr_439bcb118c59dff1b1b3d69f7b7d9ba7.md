Line 6 gets the Nth character of the input string using GetSubText() and assigns it to the variable ch (short for character). The code then converts the character to uppercase (line 8) and compares that uppercase letter with the vowel characters (line 9). If the character is a vowel, count increases by one (line 10). When the loop ends, the program displays the number of vowels counted (lines 13–14). Here’s a sample output from this program:

```
Enter a sentence: Small Basic is fun
Your sentence contains [5] vowels.

Enter a sentence: Giants leave nasty diapers.
Your sentence contains [9] vowels.
```

# TRY IT OUT 18-5

Convert the code in Listing 18-5 into a game for two players. The first player enters a word, and the second player has to guess the number of vowels in the word. Then the players alternate turns. A player scores one point for each correct guess. End the game after ten rounds and display the winner.

# Palindrome Number Checker

In this section, we’ll write a program that checks whether an integer entered by a user is a palindrome. A palindrome is a number, word, or phrase that reads the same backward and forward. For example, 1234321 and 1122332211 are palindromes. Likewise, racecar, Hannah, and Bob are also palindromes.

Let’s look at the input number 12344321 shown in Figure 18-4.

![](bbox=[0.25, 0.64, 0.8, 0.8])

Figure 18-4: Using two variables to check whether or not a number is a palindrome

To check whether a number is a palindrome, you need to compare the first and eighth digits, the second and seventh digits, the third and