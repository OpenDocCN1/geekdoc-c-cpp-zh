You must clearly differentiate that the expression ted refers to the value 1776, while *ted (with an asterisk * preceding the identifier) refers to the value stored at address 1776, which in this case is 25. Notice the difference of including or not including the dereference operator (I have included an explanatory commentary of how each of these two expressions could be read):

```
beth = ted;
beth = *ted;
// beth equal to ted ( 1776 )
// beth equal to value pointed by ted ( 25 )
```

Notice the difference between the reference and dereference operators:

& is the reference operator and can be read as “address of”

* is the dereference operator and can be read as “value pointed by”