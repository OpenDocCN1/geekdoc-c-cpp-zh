```
float hyp(int legA, int legB)
{
  float result;
  result = sqrt((legA * legA) + (legB * legB));
}
```

We also need to return this calculated result:

```
float hyp(int legA, int legB)
{
  float result;
  result = sqrt((legA * legA) + (legB * legB));
  return result;
}
```

We can now use our new hyp() function in the setup() function simply by making the following change to the assignment statement:

```
hypotenuse = hyp(leg1, leg2);
```

Thus, our entire program is now

```
void setup()
{
  size(300, 300);

  int leg1;
  leg1 = 150;

  int leg2;
  leg2 = 200;

  triangle(0, 0, leg1, 0, 0, leg2);

  float hypotenuse;
  hypotenuse = hyp(leg1, leg2);
  println("Hypotenuse: " + hypotenuse);
}

float hyp(int legA, int legB)
{
  float result;
  result = sqrt((legA * legA) + (legB * legB));
  return result;
}
```

When we run this program, the same triangle is drawn as before. However, the int variables leg1 and leg2 are now supplied as arguments in the call to the hyp() function.