```
void draw()
{
    background(204, 204, 204);

    littleCircle.render();
    bigCircle.render();
}
```

```
class Circle
{
    int column;
    int row;
    int diameter;

    Circle(int columnInitial, int rowInitial, int diameterInitial)
    {
        column = columnInitial;
        row = rowInitial;
        diameter = diameterInitial;
    }

    void render()
    {
        ellipse(column, row, diameter, diameter);
    }
}
```

Now, we'll create another instance method inside our Circle class definition that will enable each Circle object to update its position. We do not need this method to return a value, so it will be a void method.

```
void update()
{
}
```

We'll have this update() method check whether or not the mouse pointer is currently over the rendering of this Circle object on the canvas by determining whether or not the distance between the center of the circle and the tip of the mouse pointer is less than the radius of the circle. We'll declare some local variables for this. First, we'll declare a variable to store the radius of the Circle object:

```
void update()
{
    int radius = diameter / 2;
}
```