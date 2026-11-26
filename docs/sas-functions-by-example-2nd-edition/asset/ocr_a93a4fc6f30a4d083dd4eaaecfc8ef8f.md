# **Explanation**

In this example, you want to match Social Security numbers between two files, where the two numbers may be slightly different (one digit changed or two digits transposed for example). Even though Social Security numbers are made up of digits, you can treat the values just like any other alphabetic characters. The program is first run with the CUTOFF value set to 10, with the result shown next:

```
Output from SQL when CUTOFF is set to 10

ID_1   First_SS      ID_2   Second_SS

1A     123-45-6789   1B     123-45-6789
2A     111-45-7654   2B     111-44-7654
3A     999-99-9999   4B     989-99-9999
```

When you run the same program with the CUTOFF value set to 20, you obtain an additional match—numbers 3A and 3B. These two numbers differ in the first digit, which resulted in a larger penalty. Here is the listing with CUTOFF set to 20:

```
Output from SQL when CUTOFF is set to 20

ID_1   First_SS      ID_2   Second_SS

1A     123-45-6789   1B     123-45-6789
2A     111-45-7654   2B     111-44-7654
3A     999-99-9999   3B     899-99-9999
3A     999-99-9999   4B     989-99-9999
```

# **Program 1.41: Fuzzy matching on names using the spelling distance (SPEDIS) function**

```
***Primary function: SPEDIS
***Other function: PROPCASE;

data file1;
   input @1  Name $10.
       @11 X     1.;

datalines;
Friedman   4
Shields    1
MacArthur  7
ADAMS      9
Jose       5
Lundquist  9
;
```