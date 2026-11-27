```
int valid = 0; // (-1) operational error, (1) no error
double min; // min data value
double max; // max data value
double **DoutputMatrix = NULL; // local output matrix
CString sMsg; // string to be displayed
LONG wnd_width; // window width
LONG wnd_height; // window height
RECT rect; // rectangle data structure (left, top,
right, bottom)
UINT nType = MB_OK; // style of msg. box
UINT nIDhelp = 0; // help context ID for the msg.
// -- GET OUTPUT MATRIX DATA AND DIMENSIONS
if(m_pOutputBlk == NULL)
{
return; // no data to draw
}
dOutputMatrix = m_pOutputBlk->GetOutputMatrix();
m_pOutputBlk->GetDataDimensions(nrows, ncols);
// PrintMatrix(dOutputMatrix, nrows, ncols);
// -- DETERMINE MAX/MIN DATA VALS
valid = DetermineMaxMinValues(dOutputMatrix, nrows, ncols, max, min);
if(valid == 0) // invalid data: hence nothing to graph
{
// /sMsg.Format("\n COutputBlockView::OnDraw(), no data to
graph\n\n");
// AfxMessageBox(sMsg, nType, nIDhelp);
return;
}
//sMsg.Format("\n COutputBlockView::OnDraw(), min = %lf,
max = %lf\n\n", min, max);
// AfxMessageBox(sMsg, nType, nIDhelp);
// -- DETERMINE WINDOW DIMENSIONS
GetClientRect(&rect);
wnd_width = (rect.right - rect.left); // rect.left = 0
wnd_height = (rect.bottom - rect.top); // rect.top = 0
//sMsg.Format("\n COutputBlockView::OnDraw(), wnd_width = %d,
wnd_height = %d\n\n", wnd_width, wnd_height);
// AfxMessageBox(sMsg, nType, nIDhelp);
// -- DRAW GRAPH
DrawGraph(pDC, wnd_width, wnd_height, dOutputMatrix, nrows, ncols,
max, min);
// DiagramEng( end)
}
```

Initially the pointer-to-OutputBlock, "m_pOutputBlk", is checked to make sure it is not NULL, i.e., that there exists an Output block whose data is to be obtained and subsequently drawn. If there is no data, then the function returns; otherwise, the Output block's data "m_dOutputMatrix" and dimensions ("nrows" and "ncols") are retrieved. Then a call is made to DetermineMaxMinValues() to determine the maximum and minimum values of the data for the purpose of scaling the data in the view window.

To fit the output data on the graph-like view, the window dimensions are required; initially, the GetClientRect() function is called passing the address of a RECT (rectangle) data structure and then the width and height of the view window are obtained by accessing the structure's data members.