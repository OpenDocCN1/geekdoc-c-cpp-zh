# Table 9.12 (Continued)

| 15 | GraphB.AdjustGraph(OriginB, SizeB, xMin, yMin, xMax, yMax); |
| 16 | double InitialXs[500] = {0}; double InitialYs[500] = {0}; |
| 17 | Curve1.AdjustCurve(InitialXs, InitialYs); |
| 18 | Curve2.AdjustCurve(0,InitialXs, InitialYs); |
| 19 | NumLabels = 10; |
| 20 | Label[0].AdjustTextBox(110,137, L"Earth Position, deg"); |
| 21 | Label[1].AdjustTextBox(15.45, L"Distance"); |
| 22 | Label[2].AdjustTextBox(25.60, L"To Venus"); |
| 23 | Label[3].AdjustTextBox(0.0, L"Sun"); |
| 24 | Label[4].AdjustTextBox(0.0, L"Earth Position, deg"); |
| 25 | Label[5].AdjustTextBox(0.0, L"Distance"); |
| 26 | Label[6].AdjustTextBox(0.0, L"to Mercury"); |
| 27 | Label[7].AdjustTextBox(0.0, L"Earth and Moon"); |
| 28 | Label[8].AdjustTextBox(0.0, L"Distances in"); |
| 29 | Label[9].AdjustTextBox(0,0, L"millions of kilometers"); |
| 30 | return TRUE; |
| 31 | } |

GraphB, however, is intended to appear at the upper right of the window. Its coordinates depend on window size and are specifically set in the function PositionBodiesEtc just before drawing of the graph takes place. In lines 14 and 15, its position is temporarily set to (0,0). Lines 16–18 initialize Curve1 and Curve2. In line 19, NumLabels is set to 10 for the ten text labels used in the program. Lines 20–29 then initialize the labels. Label[0]–Label[2] are initialized in lines 20–22 and are used to label GraphA, these labels are positioned directly in pixel coordinates. The positions of all of the other labels depend on window size (just as the GraphB position and the solar system). They are set in the function PositionBodiesEtc just before they are displayed. For now, lines 23–29 of OnNewDocument set these initial label positions to (0,0).

During program start up, after OnNewDocument is finished, the OnDraw function of GTPlanets executes to place the initial display in the program window and it also executes whenever window adjustments take place. In addition, as in the original planet simulation, the OnDraw function executes at every stage of the animation whenever a tick of the animation clock activates OnTimer. The first action of OnDraw (as you will see in Table 9.14) is to make a call to the document class function PositionBodiesEtc where the new body positions are calculated and also