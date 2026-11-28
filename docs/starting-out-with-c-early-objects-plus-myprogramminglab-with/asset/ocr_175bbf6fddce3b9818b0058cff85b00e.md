```
52 // arrPtr array of pointers. The array is sorted on the *
53 // values its elements point to. *
54 //********************************************************
55 void DonationList::selectSort()
56 {
57 int minIndex;
58 double *minElem;
59
60 for (int scan = 0; scan < (numDonations - 1); scan++)
61 {
62 minIndex = scan;
63 minElem = arrPtr[scan];
64 for (int index = scan + 1; index < numDonations; index++)
65 {
66 if (*arrPtr[index] < *minElem)
67 {
68 minElem = arrPtr[index];
69 minIndex = index;
70 }
71 }
72 arrPtr[minIndex] = arrPtr[scan];
73 arrPtr[scan] = minElem;
74 }
75 }
76
77 //********************************************************
78 // The show function uses cout to display the donations *
79 // array in sequential order. *
80 //********************************************************
81 void DonationList::show()
82 {
83 for (int count = 0; count < numDonations; count++)
84 cout << donations[count] << " ";
85 cout << endl;
86 }
87
88 //********************************************************
89 // The showSorted function uses cout to display the values*
90 // pointed to by the elements of the arrPtr array. Since *
91 // arrPtr is sorted, this function displays the elements *
92 // of the donations array in ascending order. *
93 //********************************************************
94 void DonationList::showSorted()
95 {
96 for (int count = 0; count < numDonations; count++)
97 cout << (*arrPtr[count]) << " ";
98 cout << endl;
99 }
```

# Implementing the Class

Program 10-19 shows how the class is used. The funds array is initialized with the 15 donation values.