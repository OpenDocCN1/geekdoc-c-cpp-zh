

最后，调用 DrawGraph() 函数以实际绘制存储在“m_dOutputMatrix”中的信号数据到视图窗口；指向 CDC 的指针、窗口尺寸和数据作为参数传递。

## 20.5.2 向 COutputBlockView::DetermineMaxMinValues() 添加函数

需要确定 Output 块的数据（即“m_dOutputMatrix”）的最大值和最小值，以便在视图窗口中适当缩放数据值。因此，向 COutputBlockView 类添加一个公共成员函数，原型为 int COutputBlockView::DetermineMaxMinValues(double **matrix, int nrows, int ncols, double &min, double &max)，并按所示编辑代码。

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

DetermineMaxMinValues() 函数首先检查 Output 数据矩阵“m_dOutputMatrix”是否存在；如果不存在，则函数将“min”和“max”设置为明显的极端值并返回零，表示无效操作。如果存在有效数据（“m_dOutputMatrix”非 NULL），则函数将第一个矩阵数据元素分配给最小值和最大值，然后遍历矩阵以查找更低或更高的值，分别更新“min”和“max”值；随后返回整数“1”，表示有效操作。

## 20.5.3 向 COutputBlockView 类添加 DrawGraph()

既然已获取 Output 块的数据“m_dOutputMatrix”、其尺寸“nrows”和“ncols”、最大和最小数据值“max”和“min”以及窗口尺寸“wnd_width”和“wnd_height”，则可将这些参数传递给图形绘制函数，以在视图窗口中实际绘制信号数据。

因此，向 COutputBlockView 类添加一个公共成员函数，原型为：void COutputBlockView::DrawGraph(CDC *pDC, LONG wnd_width, LONG wnd_height, double *dOutputMatrix, int nrows, int ncols, double max, double min)。按以下所示编辑该函数，以绘制边界框矩形区域、网格线、信号曲线（例如 f(t) 对 t）以及最后的图形标签。在 "COutputBlockView.cpp" 源文件顶部包含 "math.h" 头文件，即添加 #include <math.h>，因为 DrawGraph() 中使用了浮点数绝对值函数 fabs()。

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

