```
struct point {
    int x,y;
};

struct rect {
    struct point ne,se,sw,nw;
};
```

Write a function called RectArea() that returns an integer value equal to the area of the given rectangle. The rectangle should be passed in as an argument.

+   9. Use the same code to describe a rectangle as given in the previous problem. Write a function called RotateRect() that takes in a rectangle and rotates it 90 degrees clockwise. The function should have one parameter that passes the rectangle in and out. The function should have no return value.

+   10. Write out the memory map for the following code, providing all values at the end of execution. How many total bytes does this code declare for variables?

```
double testd;
int testi;
struct frog {
    double *x,y;
};

struct frog turtle,*apple,tv[3];

testi=2;
apple=&turtle;
apple->x=&testd;
*(turtle.x)=7.3;
(*apple).y=3.6;
turtle.y=1.5;
for (testi=0; testi<3; testi++)
    tv[testi].x=*(tv[(testi+1)%3].y);
*(tv[1].x)=6.4;
```

+   11. Write out the memory map for the following code, providing all values at the end of execution. How many total bytes does this code declare for variables?

```
struct ID {
    int number;
    float cost;
    double *barcode;
};
```