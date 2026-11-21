```
temp = inputarg(i);
    inputarg(i) = inputarg(low);
    inputarg(low) = temp;
end
outv = inputarg;
else
    outv = [];
end
end
```

The following are examples of calling the function:

```
>> packByPrice = generalPackSort(packages,'price');
>> printpackages(packByPrice)
```

```
Item #   Cost   Price   Code
587      11.11  33.33   w
123      19.99  39.95   g
456      5.99   49.99   l
```

```
>> packByCost = generalPackSort(packages,'cost');
>> printpackages(packByCost)
```

```
Item #   Cost   Price   Code
456      5.99   49.99   l
587      11.11  33.33   w
123      19.99  39.95   g
```

```
>> packByProfit = generalPackSort(packages,'profit')
packByProfit =
[]
```

# QUICK QUESTION!

Is this generalPackSort function truly general? Would it work for any vector of structures, not just one configured like packages?

Answer: It is fairly general. It will work for any vector of structures. However, the comparison will only work for numerical or character fields. Thus, as long as the field is a number or character, this function will work for any vector of structures. If the field is a vector itself (including a string), it will not work.

# 13.3.2 Sorting strings

For a matrix of strings, the sort function works exactly as shown previously for numbers. For example,