
int i, j;
cout << " str1 = " << str1 << "\n";
cout << " str2 = " << str2 << "\n";
/* Concatenation of str1 and str2 without using strcat() begins */
for (i = 0; str1[i] != '\0'; i++);
for (j = 0; str2[j] != '\0'; j++)
str1[i + j] = str2[j];
str1[i + j] = '\0';
cout << "After concatenation str1 = " << str1 << "\n";
/* Concatenation of str1 and str2 without using strcat() ends */
strcat(str1, str3);
cout << " str1 = " << str1 << "\n";
strcat(str1, "jkl");
cout << " str1 = " << str1 << "\n";
return 0;
```

### Input-Output:

```
str1 = abc
str2 = def
After concatenation str1 = abcdef
str1 = abcdefghi
str1 = abcdefghijkl
```

### Explanation

In Program 9.13, `str1`, `str2` and `str3` are declared to be arrays of char type and all are initialized strings. The integer variables `i` and `j` are to traverse the strings. String in `str2` is appended to the end of the string in `str1` by following segment of the program:

```
for (i = 0; str1[i] != '\0'; i++);
for (j = 0; str2[j] != '\0'; j++)
str1[i + j] = str2[j];
str1[i + j] = '\0';
```

The first for loop is to simply scan through the string `str1`. When the loop completes, the variable `i` points to the position of null character `\0` in `str1`. The second loop is to scan through the second string `str2` till end of it is reached. When `j` takes 0, the first character in `str2` is assigned to the position of null character in `str1`. So, the null character in `str1` is overwritten by the first character in `str2`. Subsequently, the remaining characters in `str2` are appended to `str1` and lastly, the null character `\0` is assigned to the last position of `str1`. The string in `str1`, "abcdef" is then displayed.

Then two calls are made to strcat(). In the first call, strcat(str1, str3), str3 is appended to str1. Since str3 had "ghi", str1 now becomes "abcdefghi" and is displayed. In the second call, strcat(str1, "jkl"), the string constant "jkl" is appended to str1. The new string "abcdefghijkl" in str1 is again displayed.

To find the position of one string in another string (Indexing): We will now write a program to find the position of occurrence of one string in another string. The C library provides a built-in function by name strstr() to perform this task. The program would thus simulate the working of a function.

### Program 9.14 To Find the Position Of One String In Another String (Indexing)

```
#include <iostream.h>
#include <string.h>
#include <process.h>

int main(void)
{
 char str1[20], str2[20];
 int len_str1, len_str2, i, j, flag;

 cout << "\n Enter first string \n";
 cin >> str1;
 cout << "\n Enter second string \n";
 cin >> str2;

 len_str1 = strlen(str1);
 len_str2 = strlen(str2);

 if (len_str2 > len_str1)
 {
 cout << str2 << " can not be found in " << str1 << "\n";
 exit(0);
 }

 for(i = 0; i < (len_str1 - len_str2 + 1); i++)
 {
 flag = 1;
 for(j = 0; j < len_str2; j++)
 if (str1[i + j] != str2[j])
 {
 flag = 0;
 break;
 }
 if (flag)
 break;
 }

 if (flag)
 cout << str2 << " is found in " << str1 << " at position " << i << "\n";
 else
 cout << str2 << " is not found in " << str1 << "\n";
 return 0;
}
```

### Input-Output:

Enter first string
Ravikumar
Enter second string
kumar is found in Ravikumar at position 4

### Explanation

In Program 9.14, str1 and str2 are declared to be string variables of size 20. Both can collect strings consisting of maximum 19 characters. str1 is to collect main string; str2 is to collect a string, the position of occurrence of which in str1 is to be found. len_str1 and len_str2, i, j and flag are declared to be variables of int type. len_str1 and len_str2 are to collect the lengths of str1 and str2 respectively. i and j are to traverse the strings in str1 and str2 character by character. len_str1 and len_str2 are assigned the lengths of the strings str1 and str2 respectively with the following statements:

```
len_str1 = strlen(str1);
len_str2 = strlen(str2);
```

For the string str2 to be a part of str1, essentially the length of str2 should be less than or equal to that of str1. Otherwise the question of occurrence of str2 in str1 does not arise. So the following segment of the program causes the program to exit gracefully with a proper message:

```
if (len_str2 > len_str1)
{
cout << str2 << " can not be found in " << str1 << "\n";
exit(0);
}
```

If the above condition is not true, then the procedure of finding the occurrence of str2 in str1 starts with the following segment:

```
for (i = 0; i < (len_str1 - len_str2 + 1); i++)
{
flag = 1;
for (j = 0; j < len_str2; j++)
if (str1[i + j] != str2[j])
{
flag = 0;
break;
}
if (flag)
break;
}
```

Note that there are two loops one nested within the other. The outer loop is to select the characters of the string str1 and the inner loop is to select the characters of the string str2. Also note the usage of the variable flag. During each iteration of the outer loop, it is assigned the value 1. When the inner loop is entered and if a mismatch occurs between the characters of str1 and str2, the flag variable is assigned 0 and the inner loop is prematurely exited. If the string str2 is found in str1 the flag variable, the inner loop completely executes and the variable flag retains 1. Once the value of flag is not changed to 0 within the inner loop, the outer loop is exited prematurely indicating that the string str2 is found in str1.

## 9.6 Two-dimensional Array of char Type

We now know that we can use a character array to store a string. Suppose we need to deal with a list of five strings, even though we can use five character arrays to store them by declaring them as follows:

```
char s1[20], s2[20], s3[20], s4[20], s5[20];
```

It would not be a wise idea. This is because the list of strings can not be treated as a group in the programming environment. Therefore, we cannot perform collective manipulations over the list of names. The ideal data structure would be an array of character arrays, in other words, an array of two dimensions of char type which would be declared as follows:

```
char s[5][10];
```

Here, s is declared to be a 2-D array of char type and it can accommodate 5 strings with each string having maximum 10 characters including the null character '\0'. Each string is identifiable by the array name followed by a pair of square brackets enclosing a subscript value. s[0] represents the first string, s[1] represents the second string and so on. As observed, all the five strings share a common name and are distinguishable by a subscript value.

![](img/bc211b2924a9211e08d4110028fe6150_246_0.png)

### Program 9.15 To Accept a List of Names and Display Them

```
#include <iostream.h>
int main(void)
{
   char names[5][20];
   int i;
   cout << "Enter five names \n";
   for(i = 0; i < 5; i++)
      cin >> names[i];
   cout << "List of Names \n";
   for(i = 0; i < 5; i++)
      cout << names[i] << "\n";
   return 0;
}
```

### Input-Output:

Enter five names
Harshith
Nishchith
Darshan
Prashanth
Pooja

List of Names
Harshith
Nishchith
Darshan
Prashanth
Pooja

### Explanation

In Program 9.15, `names` is declared to be two-dimensional array of `char` type of size 5*20. At maximum, it can accommodate five names and no. of characters in each name can be up to 20 characters. The following segment of the program:

```
for ( i = 0; i < 5; i++)
cin >> names[i];
```

is to accept five names into the 2-d array. Within the loop, when `i` takes 0, the first string is read into `names[0]`, when `i` takes 1, the second string is read into `names[1]` and so on.
Similarly, the segment:

```
for ( i = 0; i < 5; i++)
cout << names[i] << "\n";
```

displays all the five names on the standard output.

### 9.6.1 Initialization of a 2-d Array of char Type

Just as we initialize arrays of two-dimensions of numeric type, we can even think of initializing two-dimensional arrays of `char` type. We know that a two-dimensional array of `char` type is used to store a collection of strings. The initializer-list contains string constants separated by commas and the number of string constants should not exceed the size specified within the first pair of square brackets.

Note that the size within the second pair of square brackets is a must and the size within the first pair of square brackets is optional.

### Program 9.16 To Illustrate Initialization of Strings

```
#include <iostream.h>
int main(void)
{
char names[5][10] = { "Raghav", "Nishu", "Harshith", "Asha", "Veena" };
```
