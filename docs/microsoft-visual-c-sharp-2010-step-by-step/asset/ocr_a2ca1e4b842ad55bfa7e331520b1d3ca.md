Notice that you must specify the class that the `Square` class inherits from before any interfaces.

+   2. In the `Square` class, remove the definitions of the `sideLength`, `rect`, `locX`, and `locY` fields.

+   3. Replace the existing constructor with the following code, which calls the constructor in the base class. Notice that the body of this constructor is empty because the base class constructor performs all the initialization required.

```
```
class Square : DrawingShape, IDraw, IColor
{
    public Square(int sideLength) : base(sideLength)
    {
    }
    ...
}
```
```

+   4. Remove the `SetLocation` and `SetColor` methods from the `Square` class. The `DrawingShape` class now provides the implementation of these methods.

+   5. Modify the definition of the `Draw` method. Declare it as `public override`, and remove the reference to the `IDraw` interface. Again, the `DrawingShape` class already provides the base functionality for this method, but you will extend it with specific code required by the `Square` class.

```
```
public override void Draw(Canvas canvas)
{
    ...
}
```
```

+   6. Replace the body of the `Draw` method with the code shown in bold. These statements instantiate the `shape` field inherited from the `DrawingShape` class as a new instance of the `Rectangle` class if it has not already been instantiated, and then they call the `Draw` method in the `DrawingShape` class.

```
```
public override void Draw(Canvas canvas)
{
    if (this.shape == null)
    {
        canvas.Children.Remove(this.shape);
    }
    else
    {
        this.shape = new Rectangle();
    }
    base.Draw(canvas);
}
```
```

+   7. Repeat steps 2 through 6 for the `Circle` class, except that the constructor should be called `Circle` with a parameter called `radius`, and in the `Draw` method you should