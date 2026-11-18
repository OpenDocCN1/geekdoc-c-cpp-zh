```
public void setX(int newX)
public void setY(int newY)

// Other Methods
// Move duck to newX, newY
public void moveTo(int newX, int newY)
}
```

# What does the full implementation look like?

Taking each method in turn, the first is the constructor. The comment in the file requires that each duck is given the initial position (0, 0). The name of the duck, we can assume from the constructor's parameter list, is obtained before the object is created, then passed as the only argument to the constructor. Thus the constructor is simply:

```
public Duck(String n)
{
    x = 0;
    y = 0;
    name = n;
}
```

The selectors and mutators all follow what is by now a very familiar pattern. An example of each:

```
public int getX()
{
    return x;
}

public void setName(String n)
{
    name = n;
}
```

The final method is slightly more interesting:

```
// Move duck to newX, newY
public void moveTo(int newX, int newY)
```

This method moves a duck to a new position so it is effectively nothing more than a mutator that operates on two new position attributes at the same time. We actually saw it in the previous chapter, but it's worth looking at again here. It is implemented:

```
public void moveTo(int newX, int newY)
{
    x = newX;
    y = newY;
}
```

A side issue here is that this implementation of the class would work with any existing programs that used the implementation that Mr Martinnere has lost as a result of his unfortunate accident. The public interface hasn't been changed, and it doesn't matter whether the implementation is identical to the lost one just as long as it works correctly.