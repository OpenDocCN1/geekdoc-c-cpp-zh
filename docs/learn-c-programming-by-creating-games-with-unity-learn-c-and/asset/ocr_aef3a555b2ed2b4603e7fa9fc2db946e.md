# Figure 8-20: Displaying question marks

Tracking the score and the number of attempts
So at this stage, we have a game were we generate random words that
need to be guessed by the player. So we will start to finalize our game by
adding the following features:

+   - A starting screen.
+   - A game-over screen.
+   - Display the number of guesses.
+   - Set and display the maximum number of attempts.

Detect if all the letters in the word to be guessed were found.
Restart the level with a new word whenever the previous word has been
guessed.
Load the game-over screen if the maximum number of attempts has been
reached.

First, we will create a new splash-screen for our game; it will consist of
a new Scene with a button to proceed to the game. In this splash-screen,
we will also initialize the score to 0.

Create a new scene: from the Project view, select Create | and rename it

![](bbox=[0.13, 0.68, 0.65, 0.83])

# Figure 8-21: Creating a new Scene