
### Table 9.19 Listing of OnDraw from ColorPlotView.cpp

```
01 /* This is the listing of OnDraw */
02 void CColorPlotView::OnDraw(CDC* pDC)
03 {
04     CColorPlotDoc* pDoc = GetDocument();
05     ASSERT_VALID(pDoc); if(!pDoc)return;
06     //TODO: add draw code for native data here
07     pDoc->FillWindow(pDC);
08 }
```

The description of the graphs to be plotted by the program is shown in lines 24 through 29. Line 24 declares a CPoint object to serve as the graph origin and locates the graph toward the left side of the window. Line 25 declares a CSize object to define the size of the graph as 225x225 pixels. The AdjustGraph function in lines 26 and 27 is used to define m_GraphA, with ranges of the coordinates corresponding to those used for m_Array1. Lines 28 and 29 define m_GraphB in the same way and then line 30 moves m_GraphB to the right side of the window.

At this point we have performed some simple calculations and have created an array to carry the resulting data. We have also defined two graphs that are appropriate for color contour plotting of the array. Our next step is to arrange for the display of the graphs in the window as the program starts. Table 9.19 shows the OnDraw function for this program. It is a very simple function with the only added line of code at line 07 calling the document class function FillWindow. This is a different approach to executing display operations than we have been using. It is an approach that can be used conveniently to avoid repeated passing of document class information to the view class. With this strategy we carry out the drawing operations in the FillWindow function and since it is in the document class, all of the document class member variables are readily available for use. Notice, of course, that the display context pointer is passed into the FillWindow function so it knows where to draw.

The FillWindow function prepared here for the document class is listed in Table 9.20. The first statement in line 04 declares NumColors

### Table 9.20 Listing of FillWindow from ColorPlotDoc.cpp

```
01 /* This is the listing of CColorPlotDoc::FillWindow */
02 void CColorPlotDoc::FillWindow(CDC* pDC)
03 {
04     int NumColors = 100;
05     m_GraphA.ColorPlot(pDC, &m_Array1, NumColors);
06     m_GraphA.ShowGraph(pDC);
07     NumColors = 8;
08     m_GraphB.ColorPlot(pDC, &m_Array1, NumColors);
09     m_GraphB.ShowGraph(pDC);
10 }
```

and sets it to 100. Then line 05 calls the ColorPlot function for m_GraphA using the data of m_Array1. Line 06 calls ShowGraph for m_GraphA, drawing its axes and labels on top of the color contour plot. Line 07 now switches to NumColors = 8. The function ColorPlot is called in line 08 for m_GraphB to create a new color contour plot of m_Array1 using only eight colors. Finally, in line 09, the call to the ShowGraph function for m_GraphB puts its axes and labels in place on the contour plot.

Figure 9.4 is the result of executing this program. The example folder Chap94_ColorPlot contains the full program structure, classes and functions described in the preceding sections. The CArrays class and the new CGraphs functions may all be found in the upgraded file GraphTxtClasses.h. The contour plots described by Figure 9.4 are for a very simple absolute value function. But much more complicated functions can be handled in the same way. Section 9.6 is the conclusion of this graphing discussion and presents a graphing program in a rather complete format.

## 9.6 One Last Graphing Example

We conclude this chapter on graph plotting with a final example using basic calculations from engineering mechanics. This program can be found in the folder Chap95_StressPlots. Building and executing the program will result in the window displayed in Figure 9.6. The drawing, graphs and text displayed in the figure make direct use of the programming strategies and classes that we have just described. This final section provides an example of how Visual C++ along with basic classes and functions can be used to create customized output displays to support interactive calculations.

At the top of Figure 9.6, you can see a schematic drawing of a cantilever beam. The beam is completely fixed at the left end and free to deflect at the right end. A ten-pound load is applied to the free end and this load creates stresses (which are not material dependent) throughout the beam. The beam is 25 inches long. It has a height of one inch and a one-half inch depth. From this information, relatively standard

![](img/38091df2d0fa8b61e4b8117934be7c84_376_0.png)

### Figure 9.6 Graphs Based on Stress Calculations

engineering equations (presented in Section 9.6.2) can be used to calculate the stresses in the beam. The graph at the middle of Figure 9.6 shows the tension stress calculated for the top surface of the beam. It indicates that the stress level is zero at the free end of the beam and reaches its largest tension value of 3000 psi (pounds per square inch) at the fixed end. Although the calculated stress levels are not dependent on the material, if the material is not strong enough to support the stress, failure will result.

The graph at the bottom of the window is a color contour plot of the stresses in the beam. In this plot, the stresses are scaled from the minimum of -3000 psi to the maximum of +3000 psi. The color scaling was performed as described in Section 9.5 and results in blue colors representing the negative stresses and red colors representing the most positive stresses. Stresses near zero appear as green in the plot. The contour plot clearly shows the maximum stresses (tension) appearing at the fixed upper corner of the beam and minimum stresses (compression) appearing at the fixed lower corner of the beam.

### 9.6.1 Organization of the program

The overall structure of the StressPlots program will become apparent as you bring it into the Visual C++ environment and explore the document and view classes. Since the program has not been constructed with significant user interaction, the view class CStressPlotsView is relatively empty without added member variables or functions. Most of the work here is performed by the document class CStressPlotsDoc. The OnDraw function directly passes the drawing operations on to the document class function FillWindow (just as in Section 9.5 for the ColorPlot example). In this way, the member variables of the document class are easily available for display operations.

The header file TwoDShapes+Classes.h presented in Section 8.3 and the file GraphTxtClasses.h (Section 9.4) have also been included in the StressPlots project. If you use Class View to inspect the project, you can see the various classes readily available for geometry and graphing. Also in ClassView, you can expand the document class CStressPlotsDoc to see its full set of member variables and member functions. Member variables have been provided to handle an array, a curve, text labels, graphs and, of course, the beam characteristics.

The OnNewDocument function for the StressPlots program is shown in Table 9.21. The function has relatively few statements since we have created and used several additional functions to perform the calculations and prepare the graphs. Lines 07–11 define the beam characteristics and the load force for the calculations and place them in document class member variables. The sequence of function calls begins at line 12 where the schematic at the top of the graph is defined. The stresses plotted in the simple graph at the center of the display are calculated in the function call at line 13. The document member variable m_Array1 is filled at line 14, ready to be used for color contour plotting. Line 15 defines the labels for the display.

### Table 9.21 Listing of OnNewDocument from StressPlotsDoc.cpp

```
01 /* This is a listing of the function OnNewDocument */
02 BOOL CStressPlotsDoc::OnNewDocument()
03 {
04     if (!CDocument::OnNewDocument()) return FALSE;
05     // TODO: add reinitialization code here
06     // (SDI documents will reuse this document)
07     m_BeamLength = 25.;
08     m_BeamHeight = 1.;
09     m_BeamWidth = 0.5;
10     m_Load = 10;
11     m_BeamMomInertia = m_BeamWidth*pow(m_BeamHeight , 3.) / 12.;
12     CreateSchematicData();
13     CreateCurvePlotData();
14     CreateContourPlotData();
15     CreateLabelData();
16     return TRUE;
17 }
```
