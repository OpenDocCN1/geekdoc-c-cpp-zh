```
// Read in the next character.
\fscanf(fin, "%c", &ch);
}

// Chart header.
printf("Letter\tFrequency\n");

for (index = 0; index<26; index++) {
    // Print out this letter, and how often it occurs.
    // Note the effective use of percent codes.
    printf("%c\t%d\n",(char) ('a'+index),
           freq[index]);
}

fclose(fin);

return 0;
}
```

# Example: When Are Arrays Necessary

Many times, right after beginning programmers learn arrays, they start using them to solve all problems, even if an argument may not be necessary. It's important to remember, that certain problems with many input values do not necessitate the use of an array. For example, if we simply wanted to find the sum of a set of values, an array isn't required. We just need two variables: one to read in the current value and another to keep track of the running sum.

In the following example, we want to identify the maximum number (and how many times it appears) in a list of 100 integers read in from a file. We will accomplish this task without ever reading the values into an array. Instead, we'll simply process the numbers as we read them in, and keep track of everything we need to know at the time.

We've already discussed how to keep track of a maximum value in a list of numbers as we reading them in. Now, what we'll have to add to this solution is a case for when we equal the current maximum value.

Basically, if we read in a value equal to our current choice for maximum value, that means we have to keep track of how many of these values we have seen (for the time being). Thus, we do something like this:

```
if (score == max)
    numMax++;
```

In this code segment, score represents the last score read in, and numMax represent the number of times the maximum score has been seen.