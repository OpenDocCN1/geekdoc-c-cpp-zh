![](bbox=[0.045, 0.125, 0.475, 0.435])

+   - A0 denotes address where "Akhil" is stored.
+   - A1 denotes address where "Nikhil" is stored.
+   - A2 denotes address where "Anant" is stored.

# Figure 4.18

In the first printf(), p[0]->str is same as ( 4004->str ). As 4004 denotes the base address of the first structure, str corresponds to the address A1, which is the base address of "Nikhil". Hence this printf() prints the first string "Nikhil".

*p is another way of referring to the same element p[0] ( as you would recall that n[i] is equal to *( n + i ) ). Thus, corresponding to *p->str, "Nikhil" is outputted once again.

The third expression uses **p, which is equal to *( p[0] ), i.e. *( 4004 ), which can also be expressed as *( arr + 1 ). But the expression *( arr + 1 ) is same as arr[1]. Thus the expression **p.str can also be thought of as arr[1].str. As can be confirmed from the figure, arr[1].str gives A1, which is the base address of the string "Nikhil". Hence "Nikhil" gets printed through the printf().

After this, a function swap() is called, which takes as its arguments the base addresses of two structures, arr + 1 ( as *p equals arr + 1 ) and arr. Hence, in swap(), p1 and p2 have been declared as struct pointers. Using an auxiliary

pointer temp, the strings at ( arr + 1 )->str and arr->str are exchanged. Thus, "Akhil" is now present where "Nikhil" was and vice versa. The current contents of the array arr[ ] are now changed to:

```
{
  {"Nikhil", arr + 1},
  {"Akhil", arr + 2},
  {"Anant", arr}
}
```

Thus, "Akhil" shows up for the next two printf() s.

Let us now analyse the expression ( *p )->next->str. *p->next is same as p[0]->next. Since p[0] contains the address 4004, the term can be expressed as 4004->next, which yields the address 4008. Next, 4008->str yields A2, the base address of "Anant". Hence the printf() outputs "Anant".

After this, swap() is called once again with arguments p[0] and p[0]->next. This time p[0] contains the address 4004, while p[0]->next contains the address 4008. 4004 and 4008 represent the base addresses of the first and second structures of the array arr[ ]. In the function swap() the strings in these two structures are interchanged. So the array now looks like:

```
{
  {"Nikhil", arr + 1},
  {"Anant", arr + 2},
  {"Akhil", arr}
}
```

With this changed array, let's look at the last set of printf() s. The first of these is quite simple. p[0]->str, i.e. 4004->str yields "Anant" in keeping with the latest contents of the array.