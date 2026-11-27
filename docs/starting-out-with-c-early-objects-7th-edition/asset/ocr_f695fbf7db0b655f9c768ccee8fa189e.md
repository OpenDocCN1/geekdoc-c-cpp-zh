```
// This program illustrates animation using the
// SnapShot class.
// (See Chapter 10.)

import "SnapShot.h";

int main()
{
// Figure 1 - a snapshot of a person running
SnapShot figure1;

// Set up the coordinates for the various body parts
// of the person in the first running position.
short int head[] = { -4, -2, 2, 2, 4, 4, 2, 2, -2, -2, -4 };
short int body[] = { -4, -2, 4, -2, 4, 6, -4, 6, -4, -2 };
short int thigh1[] = { -4, 6, 2, 6, 8, 4, 4, 4, -2, 4, -4, 6 };
short int thigh2[] = { -4, 6, -2, 6, -8, 4, -4, 4, 2, 4, -4, 6 };
short int lowerleg1[] = { 4, 4, 10, 4, 10, 12, 4, 12, 2, 4, -1, 4 };
short int lowerleg2[] = { -4, 4, -10, 4, -10, 12, -4, 12, -2, 4, 1, 4 };
short int foot1[] = { 4, 12, 10, 12, 10, 14, 4, 14, 4, 12 };
short int foot2[] = { -4, 12, -10, 12, -10, 14, -4, 14, -4, 12 };

short int forearm1[] = { -4, 12, 2, 12, 4, -12 };
short int forearm2[] = { -4, 12, -2, 12, -4, -12 };
short int hand1[] = { 4, 12, 6, 12, 6, 14, 4, 14 };
short int hand2[] = { -4, 12, -6, 12, -6, 14, -4, 14 };

// Add the coordinates that make up the various body
// parts to the image map for the first running position
for (int k = 0; k < figureNum; k++) // wait
```