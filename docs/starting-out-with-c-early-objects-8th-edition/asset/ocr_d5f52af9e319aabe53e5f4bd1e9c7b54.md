# Contents of donlist.cpp

```
#include <iostream> //needed for cout
#include "donlist.h"
using namespace std;

//***********************************************************************
// Constructor. *
// The argument passed to num indicates the number of *
// elements in array passed to gifts. The gifts array *
// holds the list of donation values. The constructor *
// allocates the donations and arrPtr arrays. The gifts *
// array is copied to the donations array. The elements *
// of the arrPtr array are made to point to the elements *
// of the donations array, and then sorted in ascending *
// order by the selectSort function. *
//***********************************************************************
DonationList::DonationList(int num, double gifts[])
{
 numDonations = num;
 if (num > 0)
 {
 // Allocate an array of doubles
 donations = new double[num];
 // Allocate an array of pointers-to-doubles
 arrPtr = new double*[num];
 // Initialize the arrays
 for (int count = 0; count < numDonations; count++)
 {
 donations[count] = gifts[count];
 arrPtr[count] = &donations[count];
 }
 // Now, sort the array of pointers
 selectSort();
 }
}
//***********************************************************************
// Destructor frees the memory allocated by the constructor*
//***********************************************************************
DonationList::~DonationList()
{
 if (numDonations > 0)
 {
 delete [ ] donations;
 donations = 0;
 delete [ ] arrPtr;
 arrPtr = 0;
 }
}
//***********************************************************************
// The selectSort function performs a selection sort on the *
```