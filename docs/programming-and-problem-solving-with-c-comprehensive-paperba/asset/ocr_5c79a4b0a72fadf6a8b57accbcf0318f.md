The user should be allowed to enter one of the bets, and the application uses the rand function from <cstdlib> as the basis for computing the number that would be rolled on the wheel. It then compares this number to the bet, and reports whether it won or lost. The process repeats until the user enters a quit command.

+   3. Use object-oriented programming to develop an extension to the application of Problem 2. The new application should allow the user to enter an initial amount of money into an account. In addition to placing a bet, the user specifies an amount to go with the bet. This amount is deducted from the account; any winnings are added to the account. The current winnings or losses (difference from the original amount) should be displayed in addition to the value of the account. Winnings are computed as follows:
+   
+   - Single-number bets pay 36 times the amount placed
+   - Row bets pay 12 times the amount placed
+   - Column bets pay 3 times the amount placed
+   - Odd/even, red/black, and high/low half-bets pay 2 times the amount placed
+   - The user should not be allowed to bet more than the amount in the account.

+   4. Use object-oriented programming to develop a game application that plays the children's game of rock, paper, scissors. The user enters a letter, indicating his or her choice. When a choice is entered, the rand function from <cstdlib> is used to pick a value in the range of 1 through 3, with 1 corresponding to rock, 2 corresponding to paper, and 3 corresponding to scissors. The computer's choice is compared to the user's choice according to these rules: rock breaks scissors, scissors cut paper, paper covers rock. Choices that match are considered ties. Output a count of the wins by the user and the computer, and of the ties. The application ends when the user enters an invalid choice.

+   5. Use object-oriented programming to develop an extension to the application of Problem 4. The new application should accept either the original single letter or the full words (rock, paper, scissors). The capitalization of the words should not matter. The extended application should end only when the user enters "a" or "quit" as a choice and should prompt the user for one of the valid choices if an invalid value is entered.

+   6. Use the Computer and InstallRecord classes declared in Programming Warm-Up Exercises 10 to 14, together with the SortedList class developed in Chapter 13, as the basis for an object-oriented program that keeps track of a company's computer inventory. The company has at most 500 computers. The following operations should be supported:
+   
+   - Add a new computer to the list.
+   - Delete a computer from the list.
+   - Change the location of a computer.
+   - Print a list of all computers in inventory-number order.
+   - Print a list of all computers in a given location.
+   - Print a list of all computers of a particular brand.
+   - Print a list of all computers installed before a given date.
+   
+   The application should keep the list sorted by inventory number. It should read an initial list from a file called original.dat. At the end of processing, it should write the current data in the list onto a file called update.dat in a format that could be read back in by the program as an initial list. You will also need to develop the SimpleDate class to the degree necessary to support the application.