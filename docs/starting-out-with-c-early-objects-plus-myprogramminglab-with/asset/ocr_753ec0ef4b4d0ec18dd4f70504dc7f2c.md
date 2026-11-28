# Program 15-4 (continued)

```
public:
virtual void draw() const
{
    cout << "Drawing rectangle at " << posX << " "
         << posY << endl;
}
};
class Hexagon : public Shape
{
public:
    virtual void draw() const
    {
        cout << "Drawing hexagon at " << posX << " "
             << posY << endl;
    }
};
int main()
{
    // Create array of pointers to Shapes of various types
    const int NUM_SHAPES = 3;
    Shape * shapeArray[] = { new Hexagon(),
                             new Rectangle(),
                             new Hexagon()
                           };
    // Set positions of all the shapes
    int posX = 5, posY = 15;
    for (int k = 0; k < NUM_SHAPES; k++)
    {
        shapeArray[k]->setPosition(posX, posY);
        posX += 10;
        posY += 10;
    }

    // Draw all the shapes at their positions
    for (int j = 0; j < NUM_SHAPES; j++)
    {
        shapeArray[j]->draw();
    }
    return 0;
}
```

# Program Output

Drawing hexagon at 5 15
Drawing rectangle at 15 25
Drawing hexagon at 25 35

Program 15-4 affords another demonstration of dynamic binding and polymorphism. Consider in particular the statement
shapeArray[j]->draw();