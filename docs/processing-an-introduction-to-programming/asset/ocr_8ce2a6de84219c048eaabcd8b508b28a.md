```
void setup()
{
  size(200, 200);

  Circle littleCircle;
  littleCircle = new Circle();
  littleCircle.column = 30;
  littleCircle.row = 50;
  littleCircle.diameter = 20;
}
```

We can visualize the behind-the-scenes result of these three statements as

![](bbox=[0.3, 0.33, 0.7, 0.41])

Save the ObjectsAndClasses program. We will continue working with it in the next section.

# Using Methods

Return to the ObjectsAndClasses program. Now that the three attributes have been set to the values we desire, we are ready to ask the littleCircle object to draw itself on the canvas using the render() method (function) that is built into each Circle object. This render() method is an example of what is known as an instance method. We can also use dot notation to create a call to an object's instance method:

```
littleCircle.render();
```

Thus, our complete program is now

```
void setup()
{
  size(200, 200);

  Circle littleCircle;
  littleCircle = new Circle();

  littleCircle.column = 30;
  littleCircle.row = 50;
  littleCircle.diameter = 20;

  littleCircle.render();
}
```