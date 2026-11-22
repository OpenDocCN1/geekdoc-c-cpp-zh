
In general, one can assign as much as will fit of a source string (source) to a destination (dest) of length dest_len by using these two statements:

```c
strncpy(dest, source, dest_len - 1);
dest[dest_len - 1] = '\0';
```

Both `strcpy` and `strncpy` mimic the assignment operator in that the value they return is the string assigned (specifically, the copy that is in the destination variable). The calling function actually has two ways of referencing the results: It can either use the first argument from the call or use the function result. This characteristic is typical of string-building functions in the string library.

## Substrings

substring a fragment of a longer string

We frequently need to reference a substring of a longer character string. For example, we might want to examine the “c1” in the string “naci”, or the “30” in the string “Jan. 30, 1996”. We have already seen that function `strncpy` can be used to extract the first n characters of a string. Considering how `strncpy` works will give us insight into how we could also use this function to copy a middle or an ending portion of a string. Assuming that the prototype of `strncpy` is

```c
char *strncpy(char *dest, const char *source, size_t n);
```

## FIGURE 8.5

Execution of
strncpy(result,
s1, 9);

![](img/944e01ebbdc28f505e9d5f582696b394_485_0.png)

## FIGURE 8.6

Execution of
strncpy(result,
&s1[5], 2);

![](img/944e01ebbdc28f505e9d5f582696b394_486_0.png)

This figure reminds us that an array reference with no subscript (such as `result` and `s1`) actually represents the address of the initial array element. If we wish to use `strncpy` to extract a middle substring, we must call the function with the address of the first character to copy. For example, given the same value of `s1`, this code fragment would extract the substring “30”.

```c
strncpy(result, &s1[5], 2);
result[2] = '\0';
```

as shown in Fig. 8.6.

To extract the final characters of a source string, we can use `strcpy` as in this call to copy the 1996 at the end of `s1`.

```c
strcpy(result, &s1[9]);
```

Function `strcpy` always copies characters beginning with the initial character of a source string and continuing until a ‘\0’ has been encountered (and copied).

## EXAMPLE 8.2

Here are two approaches to extracting three substrings of the string stored in `pres`. In the first version we use string library copy functions. Notice the only case in which a programmer need not explicitly assign a ‘\0’ to end a substring is when the substring extracted includes the end of the source string. We see this case in the extraction of “quincy”. Of course, if the space allocated for `middle` were insufficient to accommodate the copied substring, `strcpy` would overflow `middle`.

```c
char last[20], first[20], middle[20];
char pres[20] = "Adams John Quincy";
strncpy(last, pres, 5);
last[5] = '\0';
strcpy(middle, &pres[12]);
strncpy(first, &pres[7], 4);
first[4] = '\0';
```

In our second version, we view Adams, John, and Quincy as tokens separated by delimiters comma and blank. We extract the three substrings by calls to string library function `strtok`. (See Table 8.1.) In the first call we provide both the source string `pres_copy` and the string of delimiters `, `. Since the first argument in the second and third calls to `strtok` is `NULL`, `strtok` continues to search and change `pres_copy`. In this version, `first`, `middle`, and `last` are pointers to pieces of the original string in `pres_copy` rather than new copies. The fact that `strtok` alters its source string is the reason we copy `pres` into `pres_copy` before extracting the tokens.

```c
char *last, *first, *middle;
char pres[20] = "Adams John Quincy";
char pres_copy[20];
strcpy(pres_copy, pres);
```

![](img/944e01ebbdc28f505e9d5f582696b394_487_0.png)

```c
last = strtok(pres_copy, ", ");
first = strtok(NULL, ", ");
middle = strtok(NULL, ", ");
```

## EXAMPLE 8.3

The program in Fig. 8.7 breaks compounds into their elemental components, assuming that each element name begins with a capital letter and that our implementation is using the ASCII character set. For example, this program would break "NaCl" into "Na" and "Cl". The `if` statement in the `for` loop tests whether the character at position `next` is uppercase. If so, `strncpy` copies into `elem` all characters from the last capital letter (at position `first`) up to (but not including) the capital letter at position `next`.

## FIGURE 8.7 Program Using strncpy and strcpy Functions to Separate Compounds into Elemental Components

```c
/*
 * Displays each elemental component of a compound
 */
#include <stdio.h>
#include <string.h>
#define CMP_LEN 30 /* size of string to hold a compound */
#define ELEM_LEN 10 /* size of string to hold a component */
int
main(void)
{
 char compound[CMP_LEN]; /* string representing a compound */
 char elem[ELEM_LEN]; /* one elemental component */
 int first, next;
 /* Gets data string representing compound */
 printf("Enter a compound> ");
 scanf("%s", compound);
 /* Displays each elemental component. These are identified
 by an initial capital letter. */
 first = 0;
 for (next = 1; next < strlen(compound); ++next)
 if (compound[next] >= 'A' && compound[next] <= 'Z') {
 strncpy(elem, compound+first, next - first);
 elem[next - first] = '\0';
 printf("%s\n", elem);
 first = next;
 }
 /* Displays the last component */
 printf("%s\n", strcpy(elem, &compound[first]));
 return (0);
}
```

Enter a compound> H2SO4
H2
S
O4

The statement

```c
printf("%s\n", strcpy(elem, &compound[first]));
```

following the loop is used to display the last component. Notice that this final call to printf takes advantage of the fact that strcpy returns as its value the starting address of the string it has just stored in elem. Because this final call to strcpy has extracted a complete string (i.e., a string ending in '\0'), we can avoid writing two statements

```c
strcpy(elem, &compound[first]);
printf("%s\n", elem);
```

by simply calling strcpy right at the spot where the value it computes is needed, that is, in the argument list for printf.

Also, check carefully the use of CMP_LEN and strlen(compound). In this program, we see again the use of part of an array. As we studied in Chapter 7, in situations like this, the declared size of the array is no longer the effective size once data have been stored in the array. The string length as found by the strlen function is the number of characters in the string up to (but not including) the null character. This length may be less or greater than the array's declared size, but the only valid lengths are from 0 to one less than the declared size. We call a string of length zero the empty string. The type of the value returned by strlen is size_t, an unsigned integer type.

string length in a character array, the number of characters before the first null character
empty string a string of length zero; the first character of the string is the null character

## EXERCISES FOR SECTION 8.2

### Self-Check

- 1. Given the string variables pres, first, and last as defined in Example 8.2, show what would be displayed by this code fragment.

```c
strncpy(first, pres, 2);
first[2] = '\0';
printf("%s", first);
printf("%s", strcpy(last, &pres[7]));
```

```c
strncpy(first, &pres[7], 2);
first[2] = '\0';
strncpy(last, &pres[14], 2);
last[2] = '\0';
printf("%s %s\n", first, last);
```

- 2. Given these declarations,

```c
char socsec[12] = "123-45-6789";
char ssnshort[7], ssn1[4], ssn2[3], ssn3[5];
```

- write statements to accomplish the following:
  - a. Store in ssnshort as much of socsec as will fit.
  - b. Store in ssn1 the first three characters of socsec.
  - c. Store in ssn2 the middle two-digit portion of socsec.
  - d. Store in ssn3 the final four digits of socsec.
  - Be sure your statements store valid strings in each variable.

### Programming

- 1. Write a program to take a product code from Millie's Mail-Order Catalog (MMOC) and separate it into its component parts. An MMOC product code begins with one or more letters identifying the warehouse where the product is stored. Next comes the one or more digits that are the product ID. The final field of the string starts with a capital letter and represents qualifiers such as size, color, and so on. For example, ATL1203S14 stands for product 1203, size 14, in the Atlanta warehouse. Write a program that takes a code, finds the position of the first digit and of the first letter after the digits, and uses strcpy and strncpy to display a report such as the following:

Warehouse: ATL
Product: 1203
Qualifiers: S14

- 2. Complete function trim_blanks whose purpose is to take a single string input parameter (to_trim) and return a copy of the string with leading and trailing blanks removed. Use strcpy in trim_blanks.

![](img/944e01ebbdc28f505e9d5f582696b394_490_0.png)

```c
char * trim_blanks(char       *trimmed,   /* output */
                 const char *to_trim)   /* input  */
{
    /* Find subscript of first nonblank in to_trim  */

    /* Find subscript of last nonblank in to_trim   */

    /* Use strcpy to store trimmed string in trimmed */
}
```
