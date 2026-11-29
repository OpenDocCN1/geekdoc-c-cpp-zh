# Table 2-3: Punctuation Decoding Mode

| Number | Symbol |
| :--- | :--- |
| 1 | ! |
| 2 | ? |
| 3 | . |
| 4 | , |
| 5 | [space] |
| 6 | ; |
| 7 | " |
| 8 | ' |

As with the Luhn validation formula, we're going to walk through a concrete example to make sure we have all the steps straight. Figure 2-4 demonstrates a sample decoding. The original input stream is shown at the top. The processing steps proceed from the top down. Column (a) shows the current number in the input. Column (b) is the current mode, cycling from uppercase (U) to lowercase (L) to punctuation (P). Column (c) shows the divisor for the current mode. Column (d) is the remainder of dividing the current divisor in column (c) into the current input from column (a). The result is shown in column (e), either a character or, if the result in (d) is 0, a switch to the next mode in the cycle.

As with the previous problem, we can start by explicitly considering the skills we'll need to craft a solution. We need to read a string of characters until we reach an end-of-line. The characters represent a series of integers, so we need to read digit characters and convert them to integers for further processing. Once we have the integers, we need to convert the integer into a single character for output. Finally, we need some way to track the decoding mode so we know whether the current integer should be decoded into a lowercase letter, uppercase letter, or punctuation. Let's turn this into a formal list:

+   - Read character by character until we reach an end-of-line.
+   - Convert a series of characters representing a number to an integer.
+   - Convert an integer 1–26 into an uppercase letter.
+   - Convert an integer 1–26 into a lowercase letter.
+   - Convert an integer 1–8 into a punctuation symbol based on Table 2-3.
+   - Track a decoding mode.

The first item is something we already know how to do from the previous problem. Furthermore, although we only dealt with individual digits in the Luhn validation formula, I suspect some of what we did there will also be helpful on the second item of our list. The finished code for the Luhn algorithm is probably still fresh in your mind, but if you put the book down between that problem and this one, you'll want to go back and review that code. In general, when the description of a current problem “rings bells,” you'll want to dig out any similar code from your archives for study.