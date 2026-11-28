# Program 10-14 (continued)

```
// Get the sales figures for each day
cout << "Enter the sales figures below.\n";
for (int count = 0; count < numDays; count++)
{
    cout << "Day " << (count + 1) << ": ";
    cin >> sales[count];
}
// Calculate the total sales
for (int count = 0; count < numDays; count++)
{
    total += sales[count];
}
// Calculate the average sales per day
average = total / numDays;
// Display the results
cout << setprecision(2) << fixed << showpoint;
cout << "\n\nTotal Sales: $" << total << endl;
cout << "Average Sales: $" << average << endl;
// Free dynamically allocated memory
delete [] sales;
sales = 0;
return 0;
}
```

# Program Output with Example Input Shown in Bold

```
How many days of sales figures do you wish to process? 5[Enter]
Enter the sales figures below.
Day 1: 898.63[Enter]
Day 2: 652.32[Enter]
Day 3: 741.85[Enter]
Day 4: 852.96[Enter]
Day 5: 921.37[Enter]

Total Sales: $4067.13
Average Sales: $813.43
```

The statement in line 23 dynamically allocates memory for an array of doubles, using the value in numDays as the number of elements. The new operator returns the starting address of the memory allocated, and this address is assigned to the sales pointer variable. The sales variable is then used throughout the program to store the sales amounts in the array and perform the necessary calculations. In line 48 the delete operator is used to free the allocated memory.

Notice that in line 49 the value 0 is assigned to the sales pointer. It is good practice to store 0 in a pointer variable after using delete on it. First, it prevents code from inadvertently using the pointer to access the area of memory that was freed. Second, it