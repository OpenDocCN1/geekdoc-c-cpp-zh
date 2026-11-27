
Finally, the DrawGraph() function is called to actually draw the signal data stored within the “m_dOutputMatrix” in the view window; the pointer-to-CDC, window dimensions, and data are passed as arguments.

## 20.5.2 Add a COutputBlockView::DetermineMaxMinValues() FUNCTION

The maximum and minimum values of the Output block’s data, “m_dOutputMatrix”, need to be determined to scale the data values appropriately on the view window. Hence, add a public member function to the COutputBlockView class with the prototype, int COutputBlockView::DetermineMaxMinValues(double **matrix, int nrows, int ncols, double &min, double &max), and edit the code as shown.

```cpp
int COutputBlockView::DetermineMaxMinValues(double **matrix, int nrows,
 int ncols, double &min, double &max)
{
 int i;
 int j;
 double dblMax = 1.7976931348623157e+308; // max floating point limit
 double dblMin = 2.2250738585072014e-308; // min floating point limit

 // Check that the matrix has values in it, if not, return
 if(matrix == NULL)
 {
 min = dblMin; // intentionally noticeably small
 max = dblMax; // intentionally noticeably large
 return 0; // 0 denotes invalid op.
 }

 // Set max and min vals
 min = matrix[0] [0];
 max = matrix[0] [0];

 // Loop through data matrix and determine max min values.
 for(i=0; i<nrows; i++)
 {
 for(j=0; j<ncols; j++)
 {
 // Min
 if(matrix[i] [j] < min)
 {
 min = matrix[i] [j];
 }

 // Max
 if(matrix[i] [j] > max)
 {
 max = matrix[i] [j];
 }
 }
 }

 return 1; // 1 denotes valid op.
}
```

The DetermineMaxMinValues() function first checks if the Output data matrix, “m_dOutputMatrix”, exists, if not, the function sets “min” and “max” to noticeably extreme values and returns zero, denoting an invalid action. If there is valid data ("m_dOutputMatrix" is non-NULL), the function assigns the first matrix data element to the minimum and maximum values and then iterates through the matrix to find lower or higher values, updating the "min" and "max" values, respectively; the integer "1" is then returned, denoting a valid action.

## 20.5.3 Add DrawGraph() to the COutputBlockView Class

Now that the Output block's data, "m_dOutputMatrix", its dimensions, "nrows" and "ncols", the maximum and minimum data values, "max" and "min"; and the window dimensions, "wnd_width" and "wnd_height", have been obtained, these may be passed into a graph drawing function to actually draw the signal data on the view window.

Hence, add a public member function to the COutputBlockView class with the prototype: void COutputBlockView::DrawGraph(CDC *pDC, LONG wnd_width, LONG wnd_height, double *dOutputMatrix, int nrows, int ncols, double max, double min). Edit the function as shown in the following to draw the bounding box rectangular region, the grid lines, the signal curves, e.g., f(t) vs. t, and finally the graph labels. Include the "math.h" header file, i.e., add #include <math.h>, at the top of the "COutputBlockView.cpp" source file, since the floating point absolute value function, fabs(), is used in DrawGraph().

```cpp
void COutputBlockView::DrawGraph(CDC *pDC, LONG wnd_width, LONG wnd_height,
double *dOutputMatrix, int nrows, int ncols, double f_max,
double f_min)
{
// Note: pDC is a ptr to the device context of "Class Device Context" (CDC)
int i;
int j;
int border = 100; // graph box border distance from wnd edge
int box_width; // width of bounding box
int box_height; // height of bounding box
int col; // column no. of OutputMatrix
int color_cnt = 0; // color counter to select curve color.
int n_data_pts; // no. of data points per graph
int n_horiz_lines = 10; // no. of horizontal lines of grid
int n_signals_per_row; // no. of signals per row of dOutputMatrix
int n_TimeSteps; // no. of simulation time steps
int n_vertical_lines = 10; // no. of vertical lines of grid
int pen_width = 1; // pen width
int red = RGB(0,0,0); // red = RGB(255,0,0),
int green = RGB(0,255,0); // green = RGB(0,255,0),
int blue = RGB(0,0,255); // blue = RGB(0,0,255), Black = RGB(0,0,0),
White = (255,255,255)
int sig; // signal no.
double data_range; // range of data values, i.e., max - min
double delta_t; // time step size
double dot_radius = 3.0; // radius of graph curve dot
double f; // f = dOutputMatrix[.][.], i.e. an element of the Output matrix
double inter_pt_dist; // distance bw. data points in x-direc.
double t; // time value
double t_init; // initial time
double t_final; // final time
CPoint box_top_left; // top left cnr. of graph-bounding box
CPoint box_top_right; // top right cnr. of graph-bounding box
CPoint box_bottom_left; // bottom left cnr. of graph-bounding box
CPoint box_bottom_right; // bottom right cnr. of graph-bounding box
CPoint data_pt; // data point
CPoint dot_bottom_right; // graph curve dot bounding box coord (bottom_right)
CPoint dot_top_left; // graph curve dot bounding box coord (top left)
CString text_pt(0,0); // text posn
CString sMsg; // string to be displayed
CString str_label; // axes string label
UINT nType = MB_OK; // style of msg. box
UINT nIDhelp = 0; // help context ID for the msg.

// CREATE A PEN
pen_color = RGB(190, 190, 190);
CPen iPen(PS_SOLID, pen_width, pen_color);

// SET THE NEW PEN AS THE DRAWING OBJ.
CPen *pOldPen = pDC->SelectObject(&iPen);

// SET RECTANGLE POINTS
box_top_left.x = border;
box_top_left.y = border;
box_top_right.x = wnd_width - border;
box_top_right.y = border;
box_bottom_left.x = box_top_left.x;
box_bottom_left.y = wnd_height - border;
box_bottom_right.x = box_top_right.x;
box_bottom_right.y = box_bottom_left.y;

// DRAW RECTANGLE
pDC->MoveTo(box_top_left);
pDC->LineTo(box_top_right);
pDC->LineTo(box_bottom_right);
pDC->LineTo(box_bottom_left);
pDC->LineTo(box_top_left);

// DATA RANGE
data_range = fabs(f_max - f_min);

// NUMBER OF TIME STEPS AND DATA POINTS
CDiagramEngDoc *pDoc = GetDocument();
// COutputBlockView::GetDocument()
n_TimeSteps = pDoc->GetSystemModel().DetermineNTimeSteps();
n_data_pts = n_TimeSteps + 1;

// BOUNDING BOX VARS
box_width = box_top_right.x - box_top_left.x;
box_height = box_bottom_left.y - box_top_left.y;
inter_pt_dist = (double)box_width/(double)n_TimeSteps;

// DRAW BOX VERTICAL GRID LINES
for (i=0; i<=n_vertical_lines; i++)
{
    data_pt.x = box_bottom_left.x + i * ((double)box_width/(double)
    n_vertical_lines);
    data_pt.y = box_bottom_left.y;
    pDC->MoveTo(data_pt);
    data_pt.y = box_top_left.y;
    pDC->LineTo(data_pt);
}

// DRAW BOX HORIZONTAL GRID LINES
for(i=0; i<n_horiz_lines; i++)
{
    data_pt.x = box_top_left.x;
    data_pt.y = box_top_left.y + i * ((double)box_height/(double)
    n_horiz_lines);
    pDC->MoveTo(data_pt);
    data_pt.x = box_top_right.x;
    pDC->LineTo(data_pt);
}

// NUMBER OF INDEP CURVES PER ROW OF DATA
// n_signals_per_row = ncols/n_data_pts; // e.g. F(t) = [ [f_1_1,
// f_1_2], [f_2_1, f_2_2], .. [f_n_1, f_n_2] ], n_signals_per_row = 2.

// DRAW CURVES
for(j=0; j<nrows; j++) // for each row of dOutputMatrix
{
    for(sig=0; sig<n_signals_per_row; sig++) // for one or more
        signals per row
    {
        // CREATE AND SELECT A NEW PEN
        pen_color = SelectGraphCurveColor(color_cnt);
        color_cnt++;

        // Create a pen
        CPen lnew_pen(PS_SOLID, pen_width, pen_color);

        // Set the new pen as the drawing obj.
        pDC->SelectObject(&lnew_pen);

        // FOR EACH DATA/TIME POINT OF A SIGNAL
        for(i=0; i<n_data_pts; i++)
        {
            data_pt.x = box_bottom_left.x + i*inter_pt_dist;
            // x location of pt.
            col = sig + i*n_signals_per_row; // col of dOutputMatrix
            f = dOutputMatrix[j][col]; // f(.) value stored in
            dOutputMatrix
            data_pt.y = box_bottom_left.y - int( (fabs(f - f_min) /
            data_range*box_height); // y location of pt.

            //sMsg.Format( "\n j = %d, sig = %d, i = %d, f = %f,
            // data.Pt.x = %d, data.Pt.y = %d\n", j, sig, i, f,
            // data.pt.x, data.pt.y);
            //AfxMessageBox(sMsg, nType, nIDHelp);

            // Draw dot/circle about a pt
            dot_top_left.x = (int)(data_pt.x - dot_radius);
            dot_top_left.y = (int)(data_pt.y - dot_radius);
            dot_bottom_right.x = (int)(data_pt.x + dot_radius);
            dot_bottom_right.y = (int)(data_pt.y + dot_radius);
            pDC->Ellipse(dot_top_left.x, dot_top_left.y,
                dot_bottom_right.x, dot_bottom_right.y);

            // Draw line connecting pts
            if(i == 0)
            {
            }
        }
    }
}
```
