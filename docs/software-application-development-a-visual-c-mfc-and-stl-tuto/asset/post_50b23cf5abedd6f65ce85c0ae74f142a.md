
![](img/6111abe16905abce988c6281cdf49178_1110_0.png)

FIGURE B.3 A triangle block representing the arrowhead of the ith connection of side length l, where h is the hypotenuse of a subtriangle, with opposite side length d and base length l/2.

This general geometrical method to denote the position vector of a point on a rotating body follows the work of Shabana [3].

Consider Figure B.3, showing an arrowhead represented by an equilateral triangle, with base length $l$ that is composed of subtriangles with a hypotenuse $h$ and opposite side length $d$, such that the bisector of a side of the equilateral triangle is of length $h + d$. This geometry is used here to determine the global position vectors of the vertices $A_i$, $B_i$, and $C_i$ of the equilateral arrowhead triangle on the head-end of a connection.

The global position vectors of the vertices for the ith connection's arrowhead are

\(\boldsymbol{r}_{A_i} = \begin{bmatrix} r_{A_i, x} \\ r_{A_i, y} \\ r_{A_i, z} \end{bmatrix} = \begin{bmatrix} R_{i, x} \\ R_{i, y} \\ R_{i, z} \end{bmatrix} + \begin{bmatrix} \cos(\theta_i) & -\sin(\theta_i) \\ \sin(\theta_i) & \cos(\theta_i) \end{bmatrix} \begin{bmatrix} -(h+d) \\ -1/2 \end{bmatrix} \quad \text{(B.3)}\)

\(\boldsymbol{r}_{B_i} = \begin{bmatrix} r_{B_i, x} \\ r_{B_i, y} \\ r_{B_i, z} \end{bmatrix} = \begin{bmatrix} R_{i, x} \\ R_{i, y} \\ R_{i, z} \end{bmatrix} \quad \text{(B.4)}\)

and

\(\boldsymbol{r}_{C_i} = \begin{bmatrix} r_{C_i, x} \\ r_{C_i, y} \\ r_{C_i, z} \end{bmatrix} = \begin{bmatrix} R_{i, x} \\ R_{i, y} \\ R_{i, z} \end{bmatrix} + \begin{bmatrix} \cos(\theta_i) & -\sin(\theta_i) \\ \sin(\theta_i) & \cos(\theta_i) \end{bmatrix} \begin{bmatrix} -(h+d) \\ 1/2 \end{bmatrix} \quad \text{(B.5)}\)

where \(\boldsymbol{R}_i = [R_{i, x} \quad R_{i, y} \quad R_{i, z}]^T = [\text{pt\_to\_x\_m pt\_to\_y\_m pt\_to\_z\_m}]^T\) is the position vector of the end point of the connection at which the arrowhead is to be drawn, and \(\boldsymbol{h}_{B_i} = [0, 0]^T\) since the center of mass is considered to be located at point $B_i$ (for simplicity).

## B.3.2 Add the DrawArrowHead() Function

The CExp10View::OnDraw() function calls CExp10Doc::DrawConnections(), and this function then calls CConnection::DrawConnection(). However, here an arrowhead is to be drawn from within the CConnection::DrawConnection() function. Hence, add a public member function to the CConnection class with the prototype, void CConnection::DrawArrowHead(CDC *pDC). Make a call to DrawArrowHead() from within DrawConnection() as shown in the following.

```
void CConnection::DrawConnection(CDC *pDC)
{
// Draw a line from the m_ptFrom pt. to the m_ptTo pt.
pDC->MoveTo(m_ptFrom);
pDC->LineTo(m_ptTo);

// Draw arrow head
DrawArrowHead(pDC);
}
```

Now the polygon triangle representing the arrowhead needs to be filled in the DrawArrowHead() function. The steps involved are as follows: create a new brush, declare a pointer-to-CBrush, declare an array of points that form the polygon, add the triangle vertices to the array, select the new brush, fill the polygon, and reset the old brush (see the following code). However, as mathematical functions, i.e., sin() and cos(), are used, the math header file, "math.h," should be included, i.e., #include <math.h>, at the top of the source file, "Connection.cpp." Edit the DrawArrowHead() function as shown.

```
void CConnection::DrawArrowHead(CDC *pDC)
{
int pen_color = RGB(0,0,0); // pen color: White = RGB(255,255,255),
Black = RGB(0,0,0);
int pen_width = 1; // pen width
double d; // opp. side length of subtriangle with
hypotenuse h and base side length length/2.
double dDeltaLength = 50; // std ref delta length
double h; // hypotenuse of subtriangle with opp.
side length d and base side length length/2.
double length; // a fraction of dDeltaLength
double length_u; // length of vector u
double length_v; // length of vector v
double theta; // angle of ith body rotated positively
clockwise w.r.t. the global screen coord sys. X axis.
double u[2]; // one of two vectors used to determined angle theta
double v[2]; // one of two vectors used to determined angle theta:
// The unit vector (1,0)
CBrush *pBrush = NULL; // a ptr to brush
CPoint A; // vertex in anticlock direc from pointing
vertex
CPoint B; // vertex of arrowhead pointing in direc of
arrow (m_ptTo
CPoint C; // vertex in clock direc from pointing vertex
CPoint vertices[3]; // vertices array to hold triangle vertices
CString sMsg; // main msg string
UINT nType = MB_OK; // style of msg. box
UINT nIDHelp = 0; // help context ID for the msg.
// Assign lengths to arrowhead (triangle) paras.
length = 0.5*dDeltaLength;
d = 0.2887*length;
h = 0.5773*length;
// Print msg.
sMsg.Format("\n CConnection::DrawArrowHead(), d = %lf, h = %lf\n", d, h);
// AfxMessageBox(sMsg, nType, nIDHelp);

// Length of vecs u and v
v[0] = 1.0;
v[1] = 0.0;
u[0] = m_ptTo.x - m_ptFrom.x; // length in x direc of connection
u[1] = m_ptTo.y - m_ptFrom.y; // length in y direc of connection
length_u = sqrt(pow(u[0],2) + pow(u[1],2));
length_v = sqrt(pow(v[0],2) + pow(v[1],2));

// Angle between vecs u and v
theta = acos((u[0]*v[0] + u[1]*v[1])/(length_u*length_v));
if(u[1] < 0)
{
    theta = -theta; // negate theta if y-cmp of u < 0, since acos
    // result is an element from [0,pi] radians ONLY (non-neg).
}

// Global position vecs of arrowhead triangle vertices
A.x = m_ptTo.x + long(cos(theta)*(-(h+d)) - sin(theta)*(-length*0.5));
A.y = m_ptTo.y + long(sin(theta)*(-(h+d)) + cos(theta)*(-length*0.5));
B.x = m_ptTo.x;
B.y = m_ptTo.y;
C.x = m_ptTo.x + long(cos(theta)*(-(h+d)) - sin(theta)*(length*0.5));
C.y = m_ptTo.y + long(sin(theta)*(-(h+d)) + cos(theta)*(length*0.5));

// Create the pen
CPen lpen(PS_SOLID, pen_width, pen_color);

// Select the pen as the drawing obj.
// The value returned by SelectObject() is a ptr to the obj. being
// replaced, i.e. an old-pen-ptr.
CPen *pOldPen = pDC->SelectObject(&lpen);

// Draw arrowhead
pDC->MoveTo(A);
pDC->LineTo(B);
pDC->LineTo(C);
pDC->LineTo(A);

// Prepare for filling the polygon
CBrush NewBrush(RGB(0,0,0)); // create a new brush
vertices[0] = A;
vertices[1] = B;
vertices[2] = C;

// Select the new brush
pBrush = pDC->SelectObject(&NewBrush);

// Fill the polygon
pDC->Polygon(vertices, 3);

// Reset the prev. pen and brush
pDC->SelectObject(pOldPen);
pDC->SelectObject(pBrush);
}
```

The developer will notice that the previous code simply implements the mathematical derivation provided earlier. This geometrical method of determining the arrowhead vertices to draw the arrowhead is required in order that the direction of the connection be accurately represented.

## B.3.3 ADD CODE TO ALLOW DYNAMIC DRAWING ON MOUSE MOVEMENT

Currently upon moving the mouse, the CExp10View::OnMouseMove(UINT nFlags, CPoint point) function is called. The limited explicit drawing within OnMouseMove() simply draws a line from "_m_ptOrigin" to "point", but there are two problems:

- 1. The arrowheads are not drawn on OnLButtonUp().
- 2. The arrowheads are not drawn during mouse movement events, i.e., on OnMouseMove().

To solve these problems, only small changes need to be made to the existing code, without the need for elaborate global functions, where class code would otherwise be extracted away from a class, or the obtaining of document pointers followed by cumbersome invocation. The steps to solve these problems are as follows:

- 1. OnButtonUp() should be edited with the code Invalidate(TRUE) to make the document redraw itself.
- 2. OnMouseMove() should be edited to declare local objects of class CConnection, and DrawConnection() should be called on those objects, i.e., comment out the existing explicit drawing mechanism and make the calls as shown in the following.

```
void CExp10View::OnMouseMove(UINT nFlags, CPoint point)
{
// TODO: Add your message handler code here and/or call default
// Diagram Eng (start)
// Check to see if the left mouse btn. is down
if ((nFlags & MK_LBUTTON) == MK_LBUTTON)
{
// Check to see if mouse is captured
if(GetCapture() == this) // if what has been captured is the obj.
upon which the present fn is called.
```

![](img/6111abe16905abce988c6281cdf49178_1113_0.png)

FIGURE B.4 Connection objects may be drawn on the palette, with the arrowhead indicating the intended direction.
