+   write statements to accomplish the following:
+   a. Store in ssnshort as much of socsec as will fit.
+   b. Store in ssn1 the first three characters of socsec.
+   c. Store in ssn2 the middle two-digit portion of socsec.
+   d. Store in ssn3 the final four digits of socsec.
+   Be sure your statements store valid strings in each variable.

# Programming

+   1. Write a program to take a product code from Millie's Mail-Order Catalog (MMOC) and separate it into its component parts. An MMOC product code begins with one or more letters identifying the warehouse where the product is stored. Next comes the one or more digits that are the product ID. The final field of the string starts with a capital letter and represents qualifiers such as size, color, and so on. For example, ATL1203S14 stands for product 1203, size 14, in the Atlanta warehouse. Write a program that takes a code, finds the position of the first digit and of the first letter after the digits, and uses strcpy and strncpy to display a report such as the following:
+   Warehouse: ATL
+   Product: 1203
+   Qualifiers: S14

+   2. Complete function trim_blanks whose purpose is to take a single string input parameter (to_trim) and return a copy of the string with leading and trailing blanks removed. Use strcpy in trim_blanks.

![](bbox=[0.32, 0.59, 0.83, 0.71])

```
char * trim_blanks(char       *trimmed,   /* output */
                 const char *to_trim)   /* input  */
{
    /* Find subscript of first nonblank in to_trim  */

    /* Find subscript of last nonblank in to_trim   */

    /* Use strcpy to store trimmed string in trimmed */
}
```