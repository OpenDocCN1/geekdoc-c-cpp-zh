# Table 7.1 Listing of OnGridSize from SnapDrawView.cpp (Ver. 2.0)

01 /* This is the listing of OnGridSize */
02 void CSnapDrawView::OnGridSize()
03 {
04 // // TODO: Add your command handler code here
05 CGridSizeDialog DialogWindow;
06 CString buffer;
07 buffer.Format(L"%d", m_VGrid);
08 DialogWindow.m_DialogVGrid = buffer;
09 buffer.Format(L"%d", m_HGrid);
10 DialogWindow.m_DialogHGrid = buffer;
11 if (DialogWindow.DoModal()==IDOK)
12 {
13 m_VGrid = _wtoi(DialogWindow.m_DialogVGrid);
14 m_HGrid = _wtoi(DialogWindow.m_DialogHGrid);
15 }
16 CSnapDrawDoc* pDoc = GetDocument();
17 pDoc->UpdateAllViews(NULL);
18 }

after user inputs, lines 13 and 14 reset m_VGrid and m_HGrid to the values left in the combo boxes. The function _wtoi() is used to convert the CString objects to their integer values (wide character strings to integers). Finally, lines 16 and 17 update the window for the document. To make the CGridSizeDialog class available to the OnGridSize function, be certain that #include "GridSizeDialog.h" has been added near the top of the SnapDrawView.cpp file. It should be right after the other include statements.

This is a good place to check your programming. You should be able to build and execute your revision. When you do, the Grid Size menu bar item should be in place and if you click it, the Set Grid Size dialog window should appear with initial values of ten for the combo box entries. If you enter different numbers and click OK, your grid size won't change yet (we haven't added the code). But, if you again click the Grid Size menu bar item, the Set Grid Size dialog window should reappear containing the updated values in the combo boxes.