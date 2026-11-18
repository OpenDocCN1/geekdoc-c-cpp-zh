```
Gluint ModelView, Projection;
//////////////////////////////////////////////
int Index = 0;
void
triangle( const point4& a, const point4& b, const point4& c )
{
    vec3 normal = normalize( cross( b - a, c - b ) );
    normals[Index] = normal; points[Index] = a; Index++;
    normals[Index] = normal; points[Index] = b; Index++;
    normals[Index] = normal; points[Index] = c; Index++;
}
```

```
//////////////////////////////////////////////
point4
unit( const point4 p )
{
    float len = p.x*p.x + p.y*p.y + p.z*p.z;
    point4 t;
    if ( len > DivideByZeroTolerance ) {
        t = p / sqrt(len);
        t.w = 1.0;
    }
    return t;
}
```

```
void
divide_triangle( const point4& a, const point4& b,
                 const point4& c, int count )
{
    if ( count > 0 ) {
        point4 v1 = unit( a + b );
        point4 v2 = unit( a + c );
        point4 v3 = unit( b + c );
        divide_triangle( a, v1, v2, count - 1 );
        divide_triangle( c, v2, v3, count - 1 );
        divide_triangle( b, v3, v1, count - 1 );
        divide_triangle( v1, v3, v2, count - 1 );
    }
    else {
        triangle( a, b, c );
    }
}
```