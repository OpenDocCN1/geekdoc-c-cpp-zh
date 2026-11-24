calculation you need, or if the function simply needs to know the contents of a string to do its job.

# Character Counting Example

Earlier in this chapter we saw a segment of code that counted the number of times the character 's' appeared in a string. It seems fairly easy to generalize this task. Instead of specifically counting the character 's', couldn't we count any designated character? Namely, why not create function that takes in a string and a character and determine how many times that character appears in the string? Our code will look very similar to the previous corresponding code segment. The only difference will be that we'll store our character in a formal parameter instead of using a literal value. Here's the function:

```
int countChar(char word[], char c) {
   int i = 0, count = 0;
   while (word[i] != '\0') {
      if (word[i] == c)
         count++;
      i++;
   }
   return count;
}
```

In this implementation, rather than use the strlen function, we have chosen to utilize the fact that strings in C are terminated by the null character. We look at each item in the array word, in order, until we find the null character. As we look at each character, instead of comparing it to 's', we compare it to c, the character we are counting. Whoever calls this function can use it to count any character they want to count, not just 's'.

# Uppercase Function

The library, ctype.h, has several macros that deal with characters. One of these macros is toupper. This macro takes in a single character and returns its uppercase version. For example, the line of code:

```
printf("%c", toupper('h'));
```

would print out a single uppercase 'H'.

Given this macro, we can use it to write a function that turns a string into its uppercase version. (Namely, all lowercase letters in the string get replaced by their uppercase counterparts. The rest of the characters remain unchanged.)