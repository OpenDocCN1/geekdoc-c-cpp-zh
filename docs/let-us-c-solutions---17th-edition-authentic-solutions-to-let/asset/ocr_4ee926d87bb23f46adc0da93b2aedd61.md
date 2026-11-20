```
s++;
if ( *s == 'a' || *s == 'e' || *s == 'i' || *s == 'o' || *s == 'u') count ++;
}
s++;
}
printf( "No. of occurrences: %d\n", count);
return 0;
}
```

(f) Write a program that receives an integer (less than or equal to nine digits in length) and prints out the number in words. For example, if the number input is 12342, then the output should be Twelve Thousand Three Hundred Forty Two.
Program:
/* Convert number to words */

```
include<stdio.h>
void convert (long, char []);
char *one[] = {
 "", "One", "Two", "Three", "Four", "Five",
 "Six", "Seven", "Eight", "Nine", "Ten",
 "Eleven", "Twelve", "Thirteen", "Fourteen",
 "Fifteen", "Sixteen", "Seventeen", "Eighteen",
 "Nineteen"
};
char *ten[] = {
 "", "", "Twenty", "Thirty", "Forty", "Fifty",
 "Sixty", "Seventy", "Eighty", "Ninety"
};
int main()
```