
## Table 3.12 Listing of Functions.cpp

```
/* This is the file Functions.cpp */
#include "DocView.h"
CDocStore::CDocStore() {
    m_Acceleration = 0.;
    m_TotalTime = 0.;
    m_FinalVelocity = 0.;
    m_FinalPosition = 0.;
}
void CDocStore::UpdateDoc(double a, double t) {
    m_Acceleration = a;
    m_TotalTime = t;
    m_FinalVelocity = m_Acceleration*m_TotalTime;
    m_FinalPosition=m_Acceleration*m_TotalTime*m_TotalTime/2.;
}
CDocView::CDocView( );
void CDocView::DisplayDoc(CDocStore DocName) {
    double Out1 = DocName.m_Acceleration;
    double Out2 = DocName.m_TotalTime;
    double Out3 = DocName.m_FinalVelocity;
    double Out4 = DocName.m_FinalPosition;
    printf("Starting with zero initial velocity and position");
    printf("Constant acceleration level = %6.2f m",Out1);
    printf("Total acceleration time = %6.2f s",Out2);
    printf("Final velocity = %6.2f",Out3);
    printf("Final position = %6.2f m",Out4);
}
```

receive an argument that is an object of the class CDocStore — so that it knows the name of the document containing the data which it is expected to display and it will be able to have access to the data.

Let's look at the function prototypes for the DocView project contained in the file Functions.cpp and shown in Table 3.12. The document constructor function is shown in lines 03–07. It has an empty input argument list as you can see in line 03. However, it does initialize all of the member variables to zero. This may be desirable so that storage space for these variables is not filled with arbitrary values. The UpdateDoc member function is re-declared and prototyped in lines 08–12. As you can see, this function receives the given acceleration level and the total time. It sets the member variables for acceleration and total time to equal the function input values. Then, it also calculates the final velocity and the final position member variables according to the well-known physics equations shown in lines 11 and 12.

Now consider the CDocView viewing class. Notice first, in line 13, that its constructor function is empty and that there are no member variables to set. The function DisplayDoc is re-declared and prototyped in lines 14–23. This is the function that actually “displays” the CDocStore member variables. In this function, lines 15–18 obtain the values of the four output variables by addressing the document. Each of these output variables represents one of the member variables stored in the document object of the CDocStore class. As indicated in the re-declaration of line 14, DocName is used to refer to the document object within the DisplayDoc function. You can see this in lines 15–18 where each of the member variables is addressed. The output, along with some simple labeling, is displayed by the printf statements in lines 19–23 of the DisplayDoc function.

In Tables 3.11 and 3.12 we have described our simulated document and view classes called CDocStore and CDocView, respectively. A project based on these classes relies on the file DocView.cpp from the folder Chap38_DocView. This file contains the function main() for the project and is shown in Table 3.13. It makes use of the classes CDocStore and CDocView to carry out the program operations. In the simple declaration statement of line 07, “aDocument” is declared as an object of the CDocStore class. This simple declaration can be made because the CDocStore constructor function does not require any input arguments. Similarly, an object called “aDisplay” of the CDocView class is declared on line 08. In line 09, the UpdateDoc function sets the values of the aDocument member variables using particular input values for acceleration and total time. Of course, UpdateDoc computes the resulting final velocity and position to set values for the remaining member variables of aDocument. With the document completed, line 10 displays the contents of aDocument. After a keystroke (line 11), line 12 calls the UpdateDoc function to redefine the contents of aDocument. Line 13 then displays the updated version of the document. Figure 3.8 shows the display window for the DocView project after execution is completed.

We have very much simplified the document and view concepts in the discussion above. However, as you begin using the MFC

## Table 3.13 Listing of DocView.cpp

```
/* This is the file DocView.cpp #*/
#include "DocView.h"
void main (void)
{
    double acc = 10;
    double time = 10;
    CDocStore aDocument;
    CDocView aDisplay;
    aDocument.UpdateDoc(acc,time);
    aDisplay.DisplayDoc(aDocument);
    _getch();
    aDocument.UpdateDoc(acc/2,2*time);
    aDisplay.DisplayDoc(aDocument);
    _getch();
}
```

![](img/38091df2d0fa8b61e4b8117934be7c84_118_0.png)

## Figure 3.8 The DocView Display

Application format, you will see that the basic organizational idea we have described forms the kernel of the document/view architecture. The program's data is considered to make up a “document” and a special document class is available to store and manipulate the data in the document. The second special class is developed to “view” the document. It also handles general interactions with the user to allow manipulation of the display. The MFC Application Wizard will automatically name, declare and begin prototyping many of the classes and functions that you need. Your programming will consist of “filling in the blanks” as needed for your operation. The Application Wizard also eliminates the function main() — think of it as having “main” hidden away somewhere in the Windows operating system. You must provide arrangements for your program to initialize or calculate document member variables during program execution and also provide for the member variables to be updated as user interactions make it necessary. Display operations are automatically initiated whenever a window is resized, restored or maximized. As long as you have provided the right coding, the display process will maintain a view of the document in the window on your screen or even place it on your printer.

## 3.6.2 The document pointer

There are a few more items to be addressed to help complete your picture of the document and view concepts. This section deals with the DocViewPTR project in the folder Chap39_DocViewPTR. This project is identical to the DocView project of Section 3.6.1. But, instead of using the document name as an argument for the viewing function, a pointer to the document is used. This is the most common approach in MFC Applications and requires only a minimal change in programming from the DocView project in Section 3.6.1 above. The most significant modification is to the Functions.cpp file. The new functions file for the DocViewPTR project is shown in Table 3.14. The revised DisplayDoc function is re-declared and prototyped in lines 14–23 where the argument for the DisplayDoc function has now become DocPtr — a pointer to objects of the CDocStore class. Notice that lines 15–18 now set the DisplayDoc outputs by using the pointer to access the document’s member variables.

## Table 3.14 Listing of Functions.cpp (for DocViewPTR)

```
01 /* This is the file Functions.cpp */
02
03 #include "DocViewPTR.h"
04
05 CDocStore::CDocStore() {
06     m_Acceleration = 0;
07     m_TotalTime = 0;
08     m_FinalVelocity = 0;
09     m_FinalPosition = 0;
10 }
11 void CDocStore::UpdateDoc(double a, double t) {
12     m_Acceleration = a;
13     m_TotalTime = t;
14     m_FinalVelocity = m_Acceleration * m_TotalTime;
15     m_FinalPosition=m_Acceleration*m_TotalTime*m_TotalTime/2.;
16 }
17 CDocView::CDocView() {};
18 void CDocView::DisplayDoc(CDocStore* DocPtr) {
19     double Out1 = DocPtr->m_Acceleration;
20     double Out2 = DocPtr->m_TotalTime;
21     double Out3 = DocPtr->m_FinalVelocity;
22     double Out4 = DocPtr->m_FinalPosition;
23     printf("\nStarting with zero initial velocity and position");
24     printf("\nConstant acceleration level = %6.2f \n",Out1);
25     printf("\nTotal acceleration time = %6.2f\n",Out2);
26     printf("\nFinal velocity = %6.2f\n",Out3);
27     printf("\nFinal position = %6.2f\n\n\n",Out4); }

```

The files for DocViewPTR.h and DocViewPTR.cpp are nearly unchanged from the original DocView project of the previous section and their full text will not be presented here. The two very simple changes made are: (1) to declare the DisplayDoc function in DocViewPTR.h using the pointer argument in the form:

```
void DisplayDoc(CDocStore*)
```

and (2) to call the DisplayDoc function in DocViewPTR.cpp by passing the document address instead of the document name as indicated below:

```
aDisplay.DisplayDoc(&aDocument)
```
