Next, we instantiate this object using the new operator and a call to our constructor:

```
bigCircle = new Circle(100, 150, 60);
```

Let's add a call to have this second object render itself as well:

```
bigCircle.render();
```

Thus, our program is now

```
void setup()
{
 size(200, 200);

 Circle littleCircle;
 littleCircle = new Circle(30, 50, 20);

 Circle bigCircle;
 bigCircle = new Circle(100, 150, 60);

 littleCircle.render();
 bigCircle.render();
}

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

Now, when we run our program, two objects are instantiated, which we can visualize as