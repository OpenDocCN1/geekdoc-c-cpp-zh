To see how this code works, let's trace its execution with the data values shown in the sample session. Notice that the event that controls the loop is the keying of a letter when cin expects a number. This puts the input stream into the fail state, returning false when tested. We'll keep track of the variables starCount and loopCount, as well as the logical expressions. To do so, we've numbered each line within the loops (except those containing only a left or right brace). As we trace the program, we indicate the first execution of line 3 by 3.1, the second by 3.2, and so on. Each loop iteration is enclosed by a large brace, and true and false are abbreviated as T and F (see TABLE 6.1).

# TABLE 6.1 Code Trace

| Statement | starCount | loopCount | cin | loopCount <= starCount | Output |
|---|---|---|---|---|---|
| 1.1 | 3 | — | — | — | — |
| 2.1 | 3 | — | T | — | — |
| 3.1 | 3 | 1 | — | — | — |
| 4.1 | 3 | 1 | — | T | — |
| 5.1 | 3 | 1 | — | — | * |
| 6.1 | 3 | 2 | — | — | — |
| 4.2 | 3 | 2 | — | T | — |
| 5.2 | 3 | 2 | — | — | * |
| 6.2 | 3 | 3 | — | — | — |
| 4.3 | 3 | 3 | — | T | — |
| 5.3 | 3 | 3 | — | — | * |
| 6.3 | 3 | 4 | — | — | — |
| 4.4 | 3 | 4 | — | F | — |
| 7.1 | 3 | 4 | — | — | \n (newline) |
| 8.1 | 3 | 4 | — | — | (Prompt) |
| 9.1 | 1 | 4 | — | — | — |
| 2.2 | 1 | 4 | T | — | — |
| 3.2 | 1 | 1 | — | — | — |
| 4.5 | 1 | 1 | — | T | — |
| 5.4 | 1 | 1 | — | — | * |
| 6.4 | 1 | 2 | — | — | — |
| 4.6 | 1 | 2 | — | F | — |
| 7.2 | 1 | 2 | — | — | \n (newline) |
| 8.2 | 1 | 2 | — | — | (Prompt) |
| 9.2 | 1 | 2 | — | — | — (null operation) |
| 2.3 | 1 | 2 | F | — | — |
| 10.1 | 1 | 2 | — | — | Goodbye |