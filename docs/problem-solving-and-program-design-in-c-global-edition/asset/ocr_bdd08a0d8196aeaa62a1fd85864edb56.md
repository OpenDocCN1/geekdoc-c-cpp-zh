# FIGURE 8.8 (continued)

# Output file

```
1>> In the early 1960s, designers and implementers of operating
2>> systems were faced with a significant dilemma. As people's
3>> expectations of modern operating systems escalated, so did
4>> the complexity of the systems themselves. Like other
5>> programmers solving difficult problems, the systems
6>> programmers desperately needed the readability and
7>> modularity of a powerful high-level programming language.
```

# EXERCISES FOR SECTION 8.3

# Self-Check

+   1. Given the string pres (value is "Adams, John Quincy") and the 40-character temporary variables tmp1 and tmp2, what string is displayed by the following code fragment?
+   
+   strncpy(tmp1, &pres[7], 4);
+   tmp1[4] = '\0';
+   strcat(tmp1, " ");
+   strncpy(tmp2, pres, 5);
+   tmp2[5] = '\0';
+   printf("%s\n", strcat(tmp1, tmp2));

+   2. There is an error in the last line of the following code fragment. What is the error? Why is it wrong? How would you correctly achieve the intent of this call?
+   
+   strcpy(tmp1, &pres[12]);
+   strcat(tmp1, " ");
+   strcat(tmp1, pres[7]);

# Programming

+   1. Write a function bracket_by_len that takes a word as an input argument and returns the word bracketed to indicate its length. Words less than five characters long are bracketed with << >>, words five to ten letters long are bracketed with (* *), and words over ten characters long are bracketed with / + /. Your function should require the calling function to provide as the first argument, space for the result, and as the third argument, the amount of space available. Consider the expected results of these calls to the function.
+   
+   bracket_by_len(tmp, "insufficiently", 20) -> "/insufficiently/"
+   bracket_by_len(tmp, "the", 20) -> "<<<the>>>"