# Table 2.5 Listing of MatrixG.cpp

```
01 /*An Example with a Global Matrix*/
02 #include <stdio.h>
03 #include <conio.h>
04 void MatrixFunc(void);
05 float aMatrix[3][2];
06 void main(void)
07 {
08     int i,j;
09     printf("\nThe initial set of values in aMatrix - (i+j)\n");
10     for(i=0;i<3;++i)
11         for(j=0;j<2;j++)
12         {
13         aMatrix[i][j] = float(i) + float(j);
14         printf("%8.2f ",aMatrix[i][j]);
15         }
16     printf("\n");
17     _getch();
18     MatrixFunc();
19     _getch();
20     printf("\n\nReturning to 'main', aMatrix is doubled again.\n");
21     for(i=0;i<3;++i)
22         for(j=0;j<2;j++)
23         {
24         aMatrix[i][j] = 2 * aMatrix[i][j];
25         printf("%8.2f ",aMatrix[i][j]);
26         }
27     printf("\n");
28     _getch();
29     }
30     _getch();
31     }
32     void MatrixFunc(void)
33     {
34         int i,j;
35         printf("\n\nFrom MatrixFunc with aMatrix doubled.\n");
36         for(i=0;i<3;++i)
37             for(j=0;j<2;j++)
38             {
39             aMatrix[i][j] = 2 * aMatrix[i][j];
40             printf("%8.2f ",aMatrix[i][j]);
41             }
42         printf("\n");
43         _getch();
44     }
```