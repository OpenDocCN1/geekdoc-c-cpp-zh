```
33      {
34          COORD currentPos;
35          currentPos.Y = row + iter->Y;
36          currentPos.X = col + iter->X;
37          SetConsoleCursorPosition(console, currentPos);
38
39          cout << ch << endl;
40      }
```

# Program 17-11

```
1  // This program illustrates animation using the
2  // ImageMap class.
3  #include "ImageMap.h"
4
5  int main()
6  {
7     // Figure 1 - a snapshot of a person running
8     ImageMap figure1;
9
10    // Set up the coordinates for the various body parts
11    // of the person in the first running position
12    short int lowerLeg1[] = { 1, 10, 2, 10, 3, 10, -1, -1};
13    short int thigh1[] = { 4, 9, 5, 8, 6, 7, 7, 6, -1, -1};
14    short int thigh2[] = { 6, 7, 7, 8, 8, 9, -1, -1};
15    short int lowerLeg2[] = { 8, 10, 8, 11, -1, -1};
16    short int torso[] = { 8, 5, 9, 4, 10, 3, 11, 2, -1, -1};
17    short int upperArms[] = { 7, 2, 6, 3, 9, 6, -1, -1
18                           , 4, 10, 5, 11, 6, -1, -1
19                         };
20    short int foreArm1[] = { 12, 5, 13, 4, -1, -1};
21    short int foreArm2[] = { 6, 3, 5, 4, -1, -1};
22    short int * figureAllParts [ ] =
23    {
24       lowerLeg1, lowerLeg2, thigh1, thigh2, torso,
25       upperArms, foreArm1, foreArm2, 0
26    };
27
28    // Add the coordinates that make up the various body
29    // parts to the image map for the first running position
30    int k = 0;
31    for (int k = 0; figureAllParts[k] != 0; k++)
32       figure1.add(figureAllParts[k]);
33
34    // Figure 2 - a snapshot of the person in a
35    // different running position
36    ImageMap figure2;
37
38    short int p2LowerLeg1[] = { 1, 11, 2, 10, 3, 9, -1, -1};
39    short int p2Thigh1[] = { 3, 9, 3, 8, 3, 7, -1, -1};
40    short int p2Thigh2[] = { 4, 7, 5, 7, 6, 7, -1, -1};
41    short int p2LowerLeg2[] = { 6, 8, 6, 9, -1, -1};
```