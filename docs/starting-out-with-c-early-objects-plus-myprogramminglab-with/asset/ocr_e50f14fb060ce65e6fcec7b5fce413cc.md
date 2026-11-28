# Contents of donlist.cpp

```
1 #include <iostream> //needed for cout
2 #include "donlist.h."
3 using namespace std;
4
5 //********************************************************************
6 // Constructor.
7 // The argument passed to num indicates the number of
8 // elements in array passed to gifts. The gifts array
9 // holds the list of donation values. The constructor
10 // allocates the donations and arrPtr arrays. The gifts
11 // array is copied to the donations array. The elements
12 // of the arrPtr array are made to point to the elements
13 // of the donations array, and then sorted in ascending
14 // order by the selectSort function
15 //********************************************************************
16 DonationList::DonationList(int num, double gifts[])
17 {
18 numDonations = num;
19 if (num > 0)
20 {
21 // Allocate an array of doubles
22 donations = new double[num];
23 // Allocate an array of pointers-to-doubles
24 arrPtr = new double*[num];
25 // Initialize the arrays
26 for (int count = 0; count < numDonations; count++)
27 {
28 donations[count] = gifts[count];
29 arrPtr[count] = &donations[count];
30 }
31 // Now, sort the array of pointers
32 selectSort();
33 }
34 }
35
36 //********************************************************************
37 // Destructor frees the memory allocated by the constructor*
38 //********************************************************************
39 DonationList::~DonationList()
40 {
41 if (numDonations > 0)
42 {
43 delete [ ] donations;
44 donations = 0;
45 delete [ ] arrPtr;
46 arrPtr = 0;
47 }
48 }
49
50 //********************************************************************
51 // The selectSort function performs a selection sort on the *
```