Putting a star before this converts this to the value a[i][j].

This program clearly illustrates the way to handle a two-dimensional array with pointers.

Although the array could have been declared as ***a, it has been declared with the dimensions of the array. Since it does not know exactly the total number of elements in the former definition, garbage values may be stored in some more locations adjacent to the array elements, which can create problems. Some compilers will cause a run time error, if the array has been declared as **a. Therefore, it would be better to specify the dimension of the array as given in the above two examples.

# POINTERS AND STRINGS

It is amply clear that a string is an array of characters. Since we have seen an array of numbers, we may want to represent a string in the same manner. We can initialize a string as given below:

```
char str [] = { 'c', 'h', 'i', 'a', ' ', 'r' };
```

This is absolutely correct. At the end of every string a NULL character '\0' is automatically inserted. However, strings can be written very easily as given below:

char *str = "char"; The compiler accepts it well when it is a string. str[0] is the address of the 0th location of str. Since the character array is stored contiguously, there is no need to know the address of each element. A program to find the length of a string is given below:

```
/*Example E12x7 to find the length of a string*/
#include <stdio.h>
int main()
{
    int wlength;
    char *wp="shri durgaya namaha";
    int wlen(char *wp);
    wlength=wlen(wp);
    printf("length of the word=%d",wlength);
}
/*function to find length*/
int wlen(char *w)
{
    int n;
    for (n=0; *w!='\0'; w++)
    n++;
    return n;
}
```

Result of program
length of the word=19

We have a library function strlen() to find the length of the string. This program carries out the same task although strlen() could be used to find the length of any string. The program serves to illustrate the concept of strings and pointers easily. It prints the length of the string in terms of the number of characters. The white spaces in between will also be counted.