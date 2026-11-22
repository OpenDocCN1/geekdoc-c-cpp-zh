```
SetLength (DatesList, 5);
// assign random values
for I := Low(DatesList) to High(DatesList) do
begin
  DatesList[I].Year := 2000 + Random (50);
  DatesList[I].Month := 1 + Random (12);
  DatesList[I].Day := 1 + Random (27);
end;

// display the values
for I := Low(DatesList) to High(DatesList) do
  Show (I, ToString + ' : ' +
    MyDateToString (DatesList[I]));
```

Given the app uses random data, the output will be different every time, and could be like the following I've captured:

+   0: 2014.11.8
+   1: 2005.9.14
+   2: 2037.9.21
+   3: 2029.3.12
+   4: 2012.7.2

# Variant Records

Since the early versions of the language, record types can also have a variant part; that is, multiple fields can be mapped to the same memory area, even if they have a different data type. (This corresponds to a union in the C language.) Alternatively, you can use these variant fields or groups of fields to access the same memory location within a record, but considering those values from different perspectives (in terms of data types). The main uses of this type were to store similar, but different data and to obtain an effect similar to that of typecasting (something used in the early days of the language, when direct typecasting was not allowed). The use of variant record types has been largely replaced by object-oriented and other modern techniques, although some system libraries use them internally in special cases.

The use of a variant record type is not type-safe and is not a recommended programming practice, particularly for beginners. You won't need to tackle them until you are really an Object Pascal expert, anyway... and that's why I decided to avoid showing you actual samples and covering this feature in more detail. If you really want a hint, have a look at the use of TVarRec I did in the demo of the section "Type-Variant Open Array Parameters".