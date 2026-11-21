+   5. a. In the Visual Studio IDE, design a Form that allows a user to select options for the background color and size and to give the Form a title. The Form should look like the one shown in Figure 14-40. Change each feature of the Form as the user makes selections. After the user clicks the “Save form settings” Button, save the color, size, and title as strings to a file and disable the button. Save the project as CustomizeAForm.

![](bbox=[0.38, 0.24, 0.76, 0.52])

# Figure 14-40 Form in CustomizeAForm project

+   b. Design a Form like the one in Figure 14-40, except include a Button to retrieve the Form settings. When the user clicks the “Retrieve form settings” Button, read the settings from the file saved in the CustomizeAForm project, and set the Form’s color, size, and title to values that were saved previously. Save the project as RetrieveCustomizedForm.

+   6. Using the Visual Studio IDE, create a Form that contains a game in which the computer randomly selects one of three letters (A, B, or C) ten times, and the user tries to guess which letter was selected. At the start of the game, read in the previous high score from a data file. (Create this file to hold “0” the first time the game is played.) Display the previous high score on the Form to show the player the score to try to beat. As the player makes each guess, show the player’s guess and the computer’s choice, and award a point if the player correctly guesses the computer’s choice. Keep a running count of the number of correct guesses. After ten random