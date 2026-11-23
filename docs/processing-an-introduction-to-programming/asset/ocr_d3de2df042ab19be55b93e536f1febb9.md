Thus, our program is now

```
Circle littleCircle;
Circle bigCircle;

void setup()
{
  size(200, 200);
  littleCircle = new Circle(30, 50, 20);
  bigCircle = new Circle(100, 150, 60);
}

void draw()
{
  background(200, 200, 200);
  littleCircle.render();
  bigCircle.render();

  if (mousePressed)
  {
    littleCircle.update();
    bigCircle.update();
  }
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

  void update()
  {
    int radius = diameter / 2;
    float mouseDistance = dist(mouseX, mouseY, column, row);
```