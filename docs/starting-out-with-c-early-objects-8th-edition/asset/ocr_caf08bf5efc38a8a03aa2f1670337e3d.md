# Program 8-27 (continued)

```
19 // Get the values and store them in a vector
20 for (int count = 0; count < numValues; count++)
21 { int tempValue;
22
23 cout << "Enter an integer value: ";
24 cin >> tempValue;
25 values.push_back(tempValue);
26 }
27 // Get the average of the values and display it
28 average = avgVector(values);
29 cout << "Average: " << average << endl;
30 return 0;
31 }
32
33 /**********************************************************************
34 * avgVector
35 * This function accepts an int vector as its argument. If
36 * the vector contains values, the function returns the
37 * average of those values. Otherwise, an error message is
38 * displayed and the function returns 0.0.
39 ************************************************************************/
40 double avgVector(vector<int> vect)
41 {
42 int total = 0; // Accumulator
43 double avg = 0.0;
44
45 if (vect.empty()) // Determine if the vector is empty
46 cout << "No values to average.\n";
47 else
48 { for (int count = 0; count < vect.size(); count++)
49 total += vect[count];
50 avg = static_cast<double>(total)/vect.size();
51 }
52 return avg;
53 }
```

# Program Output with Example Input Shown in Bold

How many values do you wish to average? **4[Enter]**
Enter an integer value: **12[Enter]**
Enter an integer value: **3[Enter]**
Enter an integer value: **7[Enter]**
Enter an integer value: **9[Enter]**
Average: 7.75

# Program Output with Different Example Input Shown in Bold

How many values do you wish to average? **0[Enter]**
No values to average.
Average: 0