```
if ( text[0] == '\0' )
    endOfText = true;
else
    totalWords += countWords (text);
}

printf ("\nThere are %i words in the above text.\n", totalWords);
return 0;
}
```

# Program 9.8 Output

Click here to view code image

Type in your text.
When you are done, press 'RETURN'.

Wendy glanced up at the ceiling where the mound of lasagna
loomed
like a mottled mountain range. Within seconds, she was
crowned with
ricotta ringlets and a tomato sauce tiara. Bits of beef
formed meaty
moles on her forehead. After the second thud, her culinary
coronation
was complete.
Return
There are 48 words in the above text.

The line labeled Return indicates the pressing of the Enter or Return key.

The endOfText variable is used as a flag to indicate when the end of the input text has been reached. The while loop is executed as long as this flag is false. Inside this loop, the program calls the readLine() function to read a line of text. The if statement then tests the input line that is stored inside the text array to see if just the Enter (or Return) key was pressed. If so, then the buffer contains the null string, in which case the endOfText flag is set to true to signal that all of the text has been entered.

If the buffer does contain some text, the countWords() function is called to count the number of words in the text array. The value that is returned by this function is added into the value of totalWords, which contains the cumulative number of words from all lines of text entered thus far.

After the while loop is exited, the program displays the value of totalWords, along with some informative text.

It might seem that the preceding program does not help to reduce your work