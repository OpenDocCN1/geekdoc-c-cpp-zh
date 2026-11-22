```
return 0;
}
//********************************************************************
// Definition of function avgVector.
// This function accepts an int vector as its argument. If
// the vector contains values, the function returns the
// average of those values. Otherwise, an error message is
// displayed and the function returns 0.0.
//********************************************************************
double avgVector(vector<int> vect)
{
   int total = 0;   // Accumulator
   double avg;      // Average
   if (vect.empty()) // Determine if the vector is empty
   {
      cout << "No values to average.\n";
      avg = 0.0;
   }
   else
   {
      for (int count = 0; count < vect.size(); count++)
         total += vect[count];
      avg = total / vect.size();
   }
   return avg;
}
```

# Program Output with Example Input Shown in Bold

How many values do you wish to average? 5 [Enter]
Enter a value: 12
Enter a value: 18
Enter a value: 3
Enter a value: 7
Enter a value: 9
Enter a value: 9
Average: 9

# Program Output with Different Example Input Shown in Bold

How many values do you wish to average? 0 [Enter]
No values to average.
Average: 0

# Summary of vector Member Functions

Table 4 provides a summary of the vector member function we have discussed, as well as some additional ones.