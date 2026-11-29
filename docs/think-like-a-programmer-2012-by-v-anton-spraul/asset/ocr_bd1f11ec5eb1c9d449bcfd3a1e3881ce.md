```
while (iter != wordlist.end()) {
    if (matchesPattern(*iter, letter, currentPattern)) {
        currentPatternCount++;
        iter = wordlist.erase(iter);
    } else {
        ++iter;
    }
}

if (currentPatternCount > maxPatternCount) {
    maxPatternCount = currentPatternCount;
    maxPattern = currentPattern;
}
currentPattern.clear();
}
```

The list arrives as a value parameter because this function is going to whittle the list down to nothing during processing, and I don't want to affect the parameter passed by the calling code. Note that maxPattern and maxPatternCount are outgoing parameters only; these will be used to send the most regularly occurring pattern and its number of occurrences back to the calling code. I remove all of the words without letter. Then I enter the main loop of the function, which continues as long as the list isn't empty. The code inside the loop has three main sections. First, a for loop constructs the pattern for the first word in the list. Then, a while loop counts how many words in the list match that pattern. Finally, we see whether this count is greater than the highest count seen so far, employing the "King of the Hill" strategy first seen in Chapter 3.

The last utility function I should need will display all of the letters guessed so far. Remember that I am storing these as an array of 26 bool values:

```
void displayGuessedLetters(bool letters[26]) {
    cout << "Letters guessed: ";
    for (int i = 0; i < 26; i++) {
        if (letters[i]) cout << (char)('a' + i) << " ";
    }
    cout << "\n";
}
```

Note that I am adding the base value of one range, in this case, the character a, to a value from another range, a technique we first employed back in Chapter 2.

Now I have all the key subtasks completed, and I'm ready to try solving the whole problem, but I have a lot of functions here that haven't been fully tested, and I would like to get them tested as soon as possible. So, rather than tackle the rest of the problem in one step, I'm going to reduce the problem. I'll do this by making some of the variables, such as the size of the puzzle word, into constants.

Because I'm going to be throwing this version away, I'm comfortable with putting the entire game-playing logic into the main function. Because the result is lengthy, though, I'm going to present the code in stages.