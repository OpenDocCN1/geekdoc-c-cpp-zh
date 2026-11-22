# FIGURE 9.6 Function reverse_input_words

```
/*
* Take n words as input and print them in reverse order on separate lines.
* Pre: n > 0
*/
void
reverse_input_words(int n)
{
    char word[WORDSIZ]; /* local variable for storing one word */
}
if (n <= 1) { /* simple case: just one word to get and print */
    scanf("%s", word);
    printf("%s\n", word);
}
} else { /* get this word; get and print the rest of the words in
reverse order; then print this word */
    scanf("%s", word);
    reverse_input_words(n - 1);
    printf("%s\n", word);
}
}
```

terminating condition a condition that is true when a recursive algorithm is processing a simple case

Like most recursive modules, the body of function reverse_input_words consists of an if statement that evaluates a terminating condition, n <= 1. When the terminating condition is true, the function is dealing with one of the problem's simple cases—printing in reverse order a list of just one word. Since reversing word order has no effect on a single-word list, for the simple case when n is less than or equal to one, we just get the word using scanf and print it.

If the terminating condition is false (n > 1), the recursive step (following else) is executed. This group of statements transfers the current input word into the memory. This group of statements transfers the current input word into the memory, gets "someone" (i.e., reverse_input_words) to take and reverse print the remaining n - 1 words of interest, and then prints the current word.

Figure 9.7 shows a trace of the function call

```
reverse_input_words(3)
```

assuming that the words "bits" "and" "bytes" are entered as data. The trace shows three separate activation frames for function reverse_input_words. Each activation