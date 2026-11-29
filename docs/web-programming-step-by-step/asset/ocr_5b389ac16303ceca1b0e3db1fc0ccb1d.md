Now we need to modify our guessLetter function to check whether the guess was correct or incorrect. We can check whether the guess appears in the random word using its indexOf method.

```
// Guesses a letter. Called when the user presses the Guess button.
function guessLetter() {
  var input = document.getElementById("guess");
  var letter = input.value;
  if (word.indexOf(letter) < 0) {
    guessCount--; // an incorrect guess
  }
  guesses += letter;
  updatePage();
}
```

Now that we're counting how many guesses the user has left, when updating the page appearance we can update the hangman image to reflect this. To manipulate the image in our JavaScript via the DOM, we must give it an id attribute in the HTML code:

```
<div><img id="hangmanpic" src="hangman6.gif" alt="hangman" /></div>
```

Recall that we have images hangman.gif through hangman10.gif, each representing the picture to show when the user has a given number of guesses left. So we'll need to set the src attribute of the image to the proper picture based on our guess count:

```
// Updates the hangman image, word clue, etc. to the current game state.
function updatePage() {
  // update hangman image
  var image = document.getElementById("hangmanpic");
  image.src = "hangman" + guessCount + ".gif";
}
```

We should also make it so that the game tells the player when he/she has won or lost the game. We can figure this out by examining our global variables. If the user has no guesses left, the game is lost. Otherwise, if there are still some underscores left in the clue string on the page, the game is still in progress. Otherwise, the user has won the game. Therefore we can add the following code to the end of the updatePage function:

```
// show the guesses the player has made
var guessesArea = document.getElementById("guesses");
if (guessCount == 0) {
  guessArea.innerHTML = "You lose.:"; // game over (loss)
} else if (clueString.indexOf("_") < 0) {
  guessArea.innerHTML = "You win!!!"; // game over (win)
} else {
  guessArea.innerHTML = "Guesses: " + guesses;
}
```

Figure 8.17 shows the appearance of the page in two different states: one where the user has lost the game and one where the game is won.