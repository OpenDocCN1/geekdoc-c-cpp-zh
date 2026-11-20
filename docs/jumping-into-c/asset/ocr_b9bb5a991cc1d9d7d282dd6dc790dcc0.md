| 1,001 | one thousand one |
| 10,001 | ten thousand one |
| 100,001 | one hundred thousand one |
| 1,000,001 | one million one |
| 10,000,001 | ten million one |
| 100,000,001 | one hundred million one |

Every three digits, we go up a level—from nothing, to thousand, to million. Moreover, for each three digit chunk, we have a pattern: “one, ten, one hundred”. We then combine them back together with the “higher level” chunks: “one thousand”, “ten thousand”, “one hundred thousand”.

Our algorithm, then, needs to start by breaking down the number into chunks of three digits, figure out what the “magnitude” is for the current chunk (thousand, million, billion) and then translate that chunk into text to combine with the magnitude. Each three digit chunk is less than one thousand, so we have a much smaller problem to solve—always a good thing. Let’s look for more patterns:

| 5 | five |
| 15 | fifteen |
| 25 | twenty five |
| 35 | thirty five |
| 45 | forty five |
| 105 | one hundred five |
| 115 | one hundred fifteen |
| 125 | one hundred twenty five |
| 135 | one hundred thirty five |
| 145 | one hundred forty five |

We have a similar pattern here: if we have a number greater than 100, the text is “X hundred”, and then we have the text for the two-digit chunk. If we don’t have a hundreds value, it’s just the text of the two digit chunk.

Now all we need to do is decide how to handle the two-digit chunks. Do you see that there is again a pattern? Except for the numbers less than 20, the pattern is always “name of the tens” “name of the ones”, which we could code with a simple series of if/else statements.

To deal with the numbers from 1 to 19, well, we’ll just have to hard-code those directly into the program—there’s no algorithm to solve that. Not that I can see anyway!

So our algorithm will look something like this:

+   1) Break the number up into chunks of 3 digits
+   2) For each three digit chunk, compute the text; append the magnitude of that chunk; append the chunks together
+   3) To compute the text of a three digit chunk, compute the number of hundreds, and convert that one digit number to text, and add “hundreds”, appending the text of the two digit chunk
+   4) To compute the text of a two digit chunk, if it’s less than 20, look it up; if it’s greater than 20, compute the number of tens, and look up the word, and append the text of the one digit number