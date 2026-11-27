
## Contents of ImageMap.cpp

```cpp
#include "ImageMap.cpp"
//
// Add an array of coordinates to the image map *
// *
void ImageMap::add(COORD coordarray[])
{
  for(int K = 0; coordarray[K].x != -1; K++)
  {
    push_back(coordarray[K]);
  }
}
//
// Allow an array of shorts to be converted to *
// an array of COORDs. This simplifies the *
// initialization process for an image *
// *
void ImageMap::add(short *coordshorts)
{
  COORD *coord = reinterpret_cast<COORD *>(coordshorts);
  add(coord);
}
//
// Show an image at a given position. The image is *
// drawn using the character ch *
// *
void ImageMap::display(char ch, int col, int row)
{
  list<COORD>::iterator iter = this->begin();
  for ( ; iter != this->end(); iter++)
  {
    COORD currentPos = *iter++;
    currentPos.X = col + iter->X;
    currentPos.Y = row + iter->Y;
    SetConsoleCursorPosition(console, currentPos);
    cout << ch << endl;
  }
}
```

Program 17-11

```cpp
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

Figure 2: addMagickFilter()

```cpp
#include <Magick++.h>
using namespace std;
// different running position
ImageMagick::Image image;
short int pixelnumber[] = { 0, 1, 2, 3, 10, 9, 8, 7, -1, -1 };
short int pixelnumber1[] = { 3, 2, 1, 0, 7, 6, 5, 4, -1, -1 };
short int pixelnumber2[] = { 0, 1, 2, 3, 4, 5, 6, 7, -1, -1 };
short int pixelnumber3[] = { 0, 1, 2, 3, 4, 5, 6, 7, -1, -1 };
short int pixelnumber4[] = { 1, 2, 3, 4, 5, 6, 7, 8, -1, -1 };
short int pixelnumber5[] = { 3, 2, 1, 0, -1, -1 };

short int pixelnumber6[] = { 1, 2, 3, 4, 5, 6, 7, 8, -1, -1 };
short int pixelnumber7[] = { 1, 2, 3, 4, 5, 6, 7, 8, -1, -1 };
short int pixelnumber8[] = { 1, 2, 3, 4, 5, 6, 7, 8, -1, -1 };
short int pixelnumber9[] = { 1, 2, 3, 4, 5, 6, 7, 8, -1, -1 };
short int pixelnumber10[] = { 1, 2, 3, 4, 5, 6, 7, 8, -1, -1 };
short int pixelnumber11[] = { 1, 2, 3, 4, 5, 6, 7, 8, -1, -1 };
short int pixelnumber12[] = { 1, 2, 3, 4, 5, 6, 7, 8, -1, -1 };
short int pixelnumber13[] = { 1, 2, 3, 4, 5, 6, 7, 8, -1, -1 };
short int pixelnumber14[] = { 1, 2, 3, 4, 5, 6, 7, 8, -1, -1 };
short int pixelnumber15[] = { 1, 2, 3, 4, 5, 6, 7, 8, -1, -1 };
short int pixelnumber16[] = { 1, 2, 3, 4, 5, 6, 7, 8, -1, -1 };
short int pixelnumber17[] = { 1, 2, 3, 4, 5, 6, 7, 8, -1, -1 };
short int pixelnumber18[] = { 1, 2, 3, 4, 5, 6, 7, 8, -1, -1 };
short int pixelnumber19[] = { 1, 2, 3, 4, 5, 6, 7, 8, -1, -1 };
short int pixelnumber20[] = { 1, 2, 3, 4, 5, 6, 7, 8, -1, -1 };
short int pixelnumber21[] = { 1, 2, 3, 4, 5, 6, 7, 8, -1, -1 };
short int pixelnumber22[] = { 1, 2, 3, 4, 5, 6, 7, 8, -1, -1 };
short int pixelnumber23[] = { 1, 2, 3, 4, 5, 6, 7, 8, -1, -1 };
short int pixelnumber24[] = { 1, 2, 3, 4, 5, 6, 7, 8, -1, -1 };
short int pixelnumber25[] = { 1, 2, 3, 4, 5, 6, 7, 8, -1, -1 };
short int pixelnumber26[] = { 1, 2, 3, 4, 5, 6, 7, 8, -1, -1 };
short int pixelnumber27[] = { 1, 2, 3, 4, 5, 6, 7, 8, -1, -1 };
short int pixelnumber28[] = { 1, 2, 3, 4, 5, 6, 7, 8, -1, -1 };
short int pixelnumber29[] = { 1, 2, 3, 4, 5, 6, 7, 8, -1, -1 };
short int pixelnumber30[] = { 1, 2, 3, 4, 5, 6, 7, 8, -1, -1 };
short int pixelnumber31[] = { 1, 2, 3, 4, 5, 6, 7, 8, -1, -1 };
short int pixelnumber32[] = { 1, 2, 3, 4, 5, 6, 7, 8, -1, -1 };
short int pixelnumber33[] = { 1, 2, 3, 4, 5, 6, 7, 8, -1, -1 };
short int pixelnumber34[] = { 1, 2, 3, 4, 5, 6, 7, 8, -1, -1 };
short int pixelnumber35[] = { 1, 2, 3, 4, 5, 6, 7, 8, -1, -1 };
short int pixelnumber36[] = { 1, 2, 3, 4, 5, 6, 7, 8, -1, -1 };
short int pixelnumber37[] = { 1, 2, 3, 4, 5, 6, 7, 8, -1, -1 };
short int pixelnumber38[] = { 1, 2, 3, 4, 5, 6, 7, 8, -1, -1 };
short int pixelnumber39[] = { 1, 2, 3, 4, 5, 6, 7, 8, -1, -1 };
short int pixelnumber40[] = { 1, 2, 3, 4, 5, 6, 7, 8, -1, -1 };
// Figure 3: a magick of a person in
ImageMagick::Image image;
// yet another running position
ImageMagick::Image image;
short int pixelnumber[] = { 4, 3, 2, 1, 0, 4, 3, 2, 1, 0, -1, -1 };
short int pixelnumber[] = { 4, 3, 2, 1, 0, 4, 3, 2, 1, 0, -1, -1 };
}
```

```cpp
60 short int pInputHigh[] = { 5, 6, 4, 7, 2, -12 };
61 short int pInputMid[] = { 3, 8, 2, 7, 5, -12 };
62 short int pInputLow[] = { 1, 9, 3, 6, 8, -12 };
63 short int pOutputHigh[] = { 0, 0, 0, 0, 0, -12 };
64 short int pOutputMid[] = { 0, 0, 0, 0, 0, -12 };
65 short int pOutputLow[] = { 0, 0, 0, 0, 0, -12 };
66 short int pInputHighPart[] = { 0, 0, 0, 0, 0, -12 };
67 short int pInputMidPart[] = { 0, 0, 0, 0, 0, -12 };
68 short int pInputLowPart[] = { 0, 0, 0, 0, 0, -12 };
69 short int *FigureBallPart[];
70
71 {
72 pInputHigh, pInputHigh, pInputHigh, pInputHigh,
73 pOutputMid, pOutputMid, pOutputMid, pOutputMid,
74 pOutputLow, pOutputLow, pOutputLow, 0 };
75
76 for (int j = 0; FigureBallPart[j] != 0; j++)
77 FigureBallPart[j] = FigureBallPart[j];
78
79 // Ask Microsoft Windows to clear the screen
80 system("cls");
81
82 // Display the position of all three figures
83 DisplaySequence(FigureHigh, FigureMid, FigureLow);
84
85 // Animate to create the appearance of
86 // running across the screen
87 for (pos = 0;
88 while (pos < 80 )
89 {
90 // Show the current image at the current position
91 DisplaySequence(FigureHigh, pos);
92 Sleep(50);
93
94 // Erase the current image
95 DisplaySequence(FigureHigh, pos);
96
97 // Move to next image in the rotation and next position
98 k = (k + 1) % 3;
99 pos = pos + 1;
100 }
101
102 return 0;
103 }
```

## Review Questions and Exercises

### Fill-in-the-Blank

- 1. The ______ points to the first node in a linked list.
- 2. A data structure that points to an object of the same type as itself is known as a(n) ______.
- 3. To indicate that a linked list is empty, you should set the pointer to its head to the value ______.
- 4. Adding a node means adding it to the end of a list.
- 5. a node means adding it to a list, but not necessarily to the end.
- 6. Through the list: a list means traveling through the list.
- 7. In a(n) list, the last node has a pointer to the first node.
- 8. In a(n) list, each node has a pointer to the one before it and the one after it.

## Algorithms Workbook

Using the LinkedList structure introduced in this chapter, write a void printFirst(LinkedList *ptr) that prints the value stored in the first node of a list passed to it as parameter. The function should print an error message and terminate the program if the list passed to it is empty.

- 10. Write a function void penultimate(LinkedList *ptr) that prints the value stored in the second to last node of a list passed to it as parameter. The function should print an error message and terminate the program if the list passed to it has less than two nodes.

- 11. Write a function double lastvalue(LinkedList *ptr) that returns the value stored in the last node of a nonempty list passed to it as parameter. The function should print an error message and terminate the program if the list passed to it is empty.

- 12. Write a function LinkedList removeFirst(LinkedList *ptr) that is passed a linked list as parameter, and removes the tail of the list: that is, it removes the first node and returns what is left. The function should deallocate the storage of the removed node. The function
