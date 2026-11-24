# Problem-Solving Case Study

TESTING: Let's take a sample of text, calculate the statistics by hand, and compare the results with the output from the program.

# Input

```
The Abacus (which appeared in the sixteenth century) was the first calculator. In the middle of the seventeenth century Blaise Pascal, a French mathematician, built and sold gear-driven mechanical machines which performed whole number addition and subtraction. (Yes, the language Pascal is named for him.)
Later in the seventeenth century a German mathematician Gottfried Wilhelm von Leibniz built the first mechanical device designed to do all four basic operations: addition, subtraction, multiplication and division. The standards of mechanical gears and levers at that time was such that the Leibniz machine was not very reliable.
```

# Expected Results

+   Total number of alphanumeric characters: 527
+   Number of uppercase letters: 15
+   Number of lowercase letters: 512
+   Number of digits: 0
+   Number of characters ignored: 5 (two pairs of parentheses and a hyphen)
+   Number of words: 96
+   Number of sentences: 5
+   Average word length: 5.489
+   Average sentence length: 19.2

# Output from the Program

```
Total number of alphanumeric characters: 527
Number of uppercase letters: 15
Number of lowercase letters: 512
Number of digits: 0
Number of characters ignored: 5
Number of words: 100
Number of sentences: 5
Average word length: 5.27
Average sentence length: 20.00
```

The number of words, average word length, and average sentence length are wrong. You recount the number of words and again come up with 96. You took care of the case where end-of-sentence markers end words by adding the number of sentences to the number of words. But endOfWord wasn't reset when