The **strftime()** function uses a **printf()** format string to control the output of a **tm**. For example: **void almost_C()**

```
```c
{
const int max = 80;
char str[max];
time_t t = time(nullptr);
tm* pt = localtime(&t);
strftime(str,max,"%D, %H:%M (%I:%M%p)\n",pt);
printf(str);
}
```
```

The output is something like:

**06/28/12, 15:38 (03:38PM)**

The **strftime()** formatting characters almost constitute a small programming language:

# ### Section 43.6

# ### Date and Time

**1263**

# ### Date and Time Formatting

+   - **%a**: Abbreviated weekday name
+   - **%A**