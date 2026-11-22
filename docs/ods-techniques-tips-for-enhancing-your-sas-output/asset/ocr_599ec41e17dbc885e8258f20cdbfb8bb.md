```
RUN;
```

Figure 3.14 shows the output from the code above.

# **Figure 3.14: Paragraphs of text created by PROC ODSTEXT**

![](bbox=[0.08, 0.16, 0.65, 0.24])

As we mentioned, lists can also be combined with paragraphs. The syntax for lists is the same as in PROC ODSLIST. Here is an example of using both paragraphs and lists.

```
PROC ODSTEXT;
  P 'Apples';
  LIST;
    ITEM 'Macintosh';
    ITEM 'Braeburn';
    ITEM 'Pink Lady';
  END;
  P 'Oranges';
  P 'Bananas';
RUN;
```

Just as with PROC ODSLIST, you can use a data set with PROC ODSTEXT. Again, the entire block of text will be produced for each observation. Here is a small example of using a data set.

```
PROC ODSTEXT DATA=sashelp.class(OBS=3);
  P name || ': ' ||
    PUT(age, BEST.) || ' ' ||
    PUT(height, BEST.) || ' ' ||
    PUT(weight, BEST.);
RUN;
```

The output from this code is shown in Figure 3.15.

# **Figure 3.15: PROC ODSTEXT output using a data set**