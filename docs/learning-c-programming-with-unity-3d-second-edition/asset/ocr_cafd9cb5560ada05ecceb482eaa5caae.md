From the array exercises we used cast from object to float, but why is this required? C# is a type-safe programming language. What this means is that your code is checked for mixed types before it’s compiled into machine-readable code. This is done to prevent any errors that show up while the code is running. When converting between types that are similar, we don’t usually see too many errors. In the following code sample, we demonstrate why we don’t want to use an integer for setting an object’s position or rotation.

```
FloatRotationY += Time.deltaTime;
/*      ^
        |      |
        |      The amount of time that's passed between Updates *
/ *      |      slowly increases FloatRotationY                    *
/*
/*
/*       cast to int
/*       |
/*       |
/*       */
IntRotationY = (int)FloatRotationY;
/*
/*   [ X.000...000 ]   only the whole digit of float gets carried through *
/ *      |              the cast from float to int                        *
/ *      |              */
/ *      only numbers past the decimal   */
/ *      are carried over                */
```

```
IntPointer.transform.localEulerAngles = new Vector3(0, IntRotationY, 0);
FloatPointer.transform.localEulerAngles = new Vector3(0, FloatRotationY, 0);
```

In the TypeCastingNumbers_Scene is a rotation indication game object. The script in control is attached to the TypeCastingNumbers game object. The white pointer has its rotation controlled with a float value that’s incremented with Time.deltaTime. The red pointer is controlled with an int value that’s cast from the value driving the white pointer.

![](bbox=[0.16, 0.52, 0.84, 0.94])