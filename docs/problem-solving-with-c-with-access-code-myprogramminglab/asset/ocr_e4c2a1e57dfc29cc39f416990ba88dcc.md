# DISPLAY 3.15 Explicitly Nested Loops (part 2 of 2)

```
<< "Each conservationist's report consists of\n"
<< "a list of numbers. Each number is the count of\n"
<< "the eggs observed in one\n"
<< "green-necked vulture nest.\n"
<< "This program then tallies\n"
<< "the total number of eggs.\n";
int number_of_reports;
cout << "How many conservationist reports are there? ";
cin >> number_of_reports;
int grand_total = 0, subtotal, count;
for (count = 1; count <= number_of_reports; count++)
{
    cout << endl << "Enter the report of "
        << "conservationist number " << count << endl;
    cout << "Enter the number of eggs in each nest.\n"
         << "Place a negative integer at the end of your list.\n";
    subtotal = 0;
    int next;
    cin >> next;
    while (next >= 0)
    {
    {
        subtotal = subtotal + next;
        cin >> next;
    }
    cout << "Total egg count for conservationist "
         << "number " << count << " is "
         << subtotal << endl;
    grand_total = grand_total + subtotal;
}
cout << endl << "Total egg count for all reports = "
     << grand_total << endl;
return 0;
}
```

# SELF-TEST EXERCISES

+   36. Write a loop that will write the word Hello to the screen ten times (when embedded in a complete program).

+   37. Write a loop that will read in a list of even numbers (such as 2, 24, 8, 6) and compute the total of the numbers on the list. The list is ended with a sentinel value. Among other things, you must decide what would be a good sentinel value to use.