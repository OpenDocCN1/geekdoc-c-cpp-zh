```
void absorb ( char *t )
{
    int i, j ;
    char *temp ;
    i = strlen ( t ) ;
    temp = t ;
    t = t + i - 1 ;
    for ( i = 0 ; i <= j ; i++ )
    {
        temp = *t ; *t = *j ; *temp ;
        j-- ;
    }
}
```

# Output

...sum of ... of ...
...put ... from ... of ...
...C ... of ... end ...

![](bbox=[0.11, 0.53, 0.38, 0.56])

# [A] Answer the following questions:

+   (a) How many bytes in memory would be occupied by the following array of pointers to strings? How many bytes would be required to store the same strings, if they are stored in a two-dimensional character array?
+   char *mess[] = {
+       "Hammer and tongs", "Tooth and nail",
+       "Spit and polish", "You and C"
+   };

+   (b) Write a program to delete all vowels from a sentence. Assume that the sentence is not more than 80 characters long.

+   (c) Write a program that will read a line and delete from it all occurrences of the word 'the'.

+   (d) Write a program that takes a set of names of individuals and abbreviates the first and middle name to their first letter.