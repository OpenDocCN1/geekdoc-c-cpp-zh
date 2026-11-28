# Program 17-11 (continued)

```
short int p2torso[] = {3, 6, 3, 5, 3, 4, 3, 3,
3, 2, 3, 1, -1, -1
};
short int p2UpperArms[] = {1, 3, 2, 3, 4, 3, 5, 3, -1, -1};
short int p2foreArm1[] = { 1, 4, 1, 5, -1, -1};
short int p2foreArm2[] = { 5, 2, 5, 1, -1, -1};
short int *figure2AllParts[] =
{
p2LowerLeg1, p2thigh1, p2thigh2, p2LowerLeg2,
p2torso, p2UpperArms, p2foreArm1, p2foreArm2, 0
};
for (int k = 0; figure2AllParts[k] != 0; k++)
figure2.add(figure2AllParts[k]);

// Figure 3- a snapshot of a person in
// yet another running position
ImageMap figure3;
short int p3torso[] = {4, 7, 4, 6, 4, 5, 4, 4,
4, 3, 4, 2, 4, 1, -1, -1
};
short int p3Thigh1[] = {5, 8, 6, 9, -1, -1};
short int p3Thigh2[] = {3, 8, 2, 9, -1, -1};
short int p3LowerLeg1[] = {6, 10, 6, 11, -1, -1};
short int p3LowerLeg2[] = {1, 8, 0, 7, -1, -1};
short int p3UpperArm1[] = {3, 4, 2, 5, -1, -1};
short int p3UpperArm2[] = {5, 4, 6, 5, -1, -1};
short int p3ForeArm1[] = {3, 6, 4, 7, -1, -1};
short int p3ForeArm2[] = {7, 4, 8, 3, -1, -1};
short int * figure3AllParts[] =
{
p3torso, p3Thigh1, p3Thigh2, p3LowerLeg1,
p3LowerLeg2,p3UpperArm1, p3UpperArm2,
p3ForeArm1, p3ForeArm2, 0
};
for (int k = 0; figure3AllParts[k] != 0; k++)
figure3.add(figure3AllParts[k]);

// Ask Microsoft Windows to clear the screen
system("cls");
// Form an array of all three figures
ImageMap *sequence[3] = {&figure1, &figure2, &figure3};

// Animate to create the appearance of
// running across the screen
k = 0;
int pos = 0;
while (pos <= 60 )
{
// Show the current image at the current position
sequence[k]-->displayAt(pos, 3);
Sleep(400);

```