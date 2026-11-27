# Program 16-11 (continued)

```
// Use the standard + operator on the elements.
cout << "\nAdding 5 to each element of intTable"
<< " and doubleTable.\n";
for (count = 0; count < SIZE; count++)
{
intTable[count] = intTable[count] + 5;
doubleTable[count] = doubleTable[count] + 5.0;
}
// Display the values in the SimpleVectors.
cout << "These values are in intTable: \n";
for (count = 0; count < SIZE; count++)
cout << intTable[count] << " ";
cout << endl;
cout << "These values are in doubleTable:\n";
for (count = 0; count < SIZE; count++)
cout << doubleTable[count] << " ";
cout << endl;
// Use the standard ++ operator on the elements.
cout << "\nIncrementing each element of intTable and"
<< " doubleTable.\n";
for (count = 0; count < SIZE; count++)
{
intTable[count]++;
doubleTable[count]++;
}
// Display the values in the SimpleVectors.
cout << "These values are in intTable: \n";
for (count = 0; count < SIZE; count++)
cout << intTable[count] << " ";
cout << endl;
cout << "These values are in doubleTable: \n";
for (count = 0; count < SIZE; count++)
cout << doubleTable[count] << " ";
cout << endl;
return 0;
}
```

# Program Output

These values are in intTable:
0 2 4 6 8 10 12 14 16 18
These values are in doubleTable:
0 2.14 4.28 6.42 8.56 10.7 12.84 14.98 17.12 19.26