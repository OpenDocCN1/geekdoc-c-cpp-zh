# Table 9.9 Listing of OnDraw from Grapher+View.cpp

```
/* This is the Listing of OnDraw #*/
void CGrapherView::OnDraw(CDC* pDC)
{
    CGrapherDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc); if(pDoc)return;
    // TODO: add draw code for native data here
    for (int i = 0; i < 6; i++)
    if (m_DisplayGraph[i]=="Yes") {
    pDoc->Graph[i].ShowGraph(pDC);
    pDoc->Graph[i].PlotPoints(pDC,&(pDoc->Curve1));
    pDoc->Graph[i].PlotLines(pDC,&(pDoc->Curve2));
    }
}
}
}
```

into the window. Lines 10 and 11 then plot Curve1 and Curve2 appropriately. After completion of the for loop, all six graphs are displayed. Of course, the display of any individual graph depends on whether the if statement of line 08 is satisfied. The array m_DisplayGraph is a member variable of the view class and each of its entries are initially set to “Yes” in the constructor CGrapherView so that all of the graphs are displayed at the start of the program.

An individual graph may be turned off by clicking on the menu bar item Display Graphs and then clicking the graph number to be removed in the resulting drop down menu,. These actions set the appropriate m_DisplayGraph entry to “No” and re-execute OnDraw. The function OnDisplayGraph1 is shown in Table 9.10 as an example. Here you can see lines 06–08 simply toggling the “Yes” and “No” values for m_DisplayGraph[0]. Line 08 executes an UpdateAllViews to redraw the window. In this way, repeated clicks of Display Graphs > Graph1 will turn the first graph off and on in the display. The program code to toggle display of the other graphs is very much the same.

Repositioning of the individual graphs in Grapher+ is controlled through the view class member variable m_PositioningGraph. This variable is initialized at zero in the constructor CGrapherView to allow positioning of the first graph in Figure 9.2. It may be changed by clicking