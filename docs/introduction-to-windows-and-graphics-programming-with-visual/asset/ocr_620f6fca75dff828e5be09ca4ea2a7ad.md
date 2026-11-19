# Table 3.14 Listing of Functions.cpp (for DocViewPTR)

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