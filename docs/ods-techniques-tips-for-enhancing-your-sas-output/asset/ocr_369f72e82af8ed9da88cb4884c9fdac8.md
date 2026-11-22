```
/* byval=m styles */
.oo[byval=m] .table th {
background-color: black;
color: white;
}

/* byval=f styles */
.oo[byval=f] .table th {
background-color: gray;
color: black;
}
```

If we apply this CSS file to our ODS HTML statement using CSSSTYLE=, we get the following output.

# Figure 4.13: Changing style attributes for each BY group

![](bbox=[0.06, 0.44, 0.96, 0.89])

This is great, but it does tie our CSS rules to the data itself. It might be nice if we could generalize the CSS so that it would work for other data sets that have two by values. To do