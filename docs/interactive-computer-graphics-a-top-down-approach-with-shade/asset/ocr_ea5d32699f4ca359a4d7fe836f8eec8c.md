```
(* NumTeapotPatches * NumQuadsPerPatch * 2 // triangles / quad );
const int NumVertices =
(* NumTriangles * 3 // vertices / triangle );

int Index = 0;
point4 points[NumVertices];

GLuint Projection;

enum { X = 0, Y = 1, Z = 2 };

//-------------------------------------------

void
divide_curve( point4 c[4], point4 r[4], point4 l[4] )
{
// Subdivide a Bezier curve into two equivalent Bezier curves:
// left (l) and right (r) sharing the midpoint of the middle
// control point
point4 t, mid = ( c[1] + c[2] ) / 2;

l[0] = c[0];
l[1] = ( c[0] + c[1] ) / 2;
l[2] = ( l[1] + mid ) / 2;

r[3] = c[3];
r[2] = ( c[2] + c[3] ) / 2;
r[1] = ( mid + r[2] ) / 2;

l[3] = r[0] = ( l[2] + r[1] ) / 2;

for ( int i = 0; i < 4; ++i ) {
l[i].w = 1.0;
r[i].w = 1.0;
}
}

//-------------------------------------------

void
draw_patch( point4 p[4][4] )
{
// Draw the quad (as two triangles) bounded by the corners of the
// Bezier patch.
points[Index++] = p[0] [0];
points[Index++] = p[3] [0];
points[Index++] = p[3] [3];
points[Index++] = p[0] [0];
points[Index++] = p[3] [3];
points[Index++] = p[3] [3];
```