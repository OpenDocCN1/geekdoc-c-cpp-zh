```
// Hangman game JavaScript code
// This file defines the event behavior for the Hangman game.

// constants
var MAX_GUESSES = 6;    // number of total guesses per game
var POSSIBLE_WORDS = ["obdurate", "verisimilitude", "defenestrate",
    "obsequious", "dissonant", "toady", "idempotent"];

// global variables
var word = "";        // random word user is trying to guess
var guesses = "";     // letters the player has guessed
var guessCount = MAX_GUESSES; // number of guesses player has left

// Chooses a new random word and displays its clue on the page.
function newGame() {
    // choose a random word
    var randomIndex = parseInt(Math.random() * POSSIBLE_WORDS.length);
    word = POSSIBLE_WORDS[randomIndex];
    guessCount = MAX_GUESSES;
    guesses = "";     // show initial word clue - all underscores
    updatePage();
}

// Guesses a letter. Called when the user presses the Guess button.
function guessLetter() {
    var input = document.getElementById("guess");
    var clue = document.getElementById("clue");
    var letter = input.value;

    if (guessCount == 0 || clue.innerHTML.indexOf("_") < 0 ||
        guesses.indexOf(letter) >= 0) {
        return;   // game is over, or already guessed this letter
    }

    guesses += letter;  // game is over, or already guessed this letter

    if (word.indexOf(letter) < 0) {
        guessCount--;   // an incorrect guess
    }

    updatePage();   // update word clue, image, etc.
}

// Updates the hangman image, word clue, etc. to the current game state.
function updatePage() {
    // update clue string such as "h _ l l _"
    var clueString = "";
    for (var i = 0; i < word.length; i++) {
        var letter = word.charAt(i);
        if (guesses.indexOf(letter) >= 0) {   // letter has been guessed
            clueString += letter + " ";
        } else {                    // not guessed
            clueString += "_ ";
        }
    }

    var clue = document.getElementById("clue");
    clue.innerHTML = clueString;
```