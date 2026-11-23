After this assignment statement is performed, the return statement is encountered, and the value stored in result is returned. We can visualize this return as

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
```

```
float hyp(int legA, int legB)
{
  float result;
  result = sqrt((legA * legA) + (legB * legB));
  return result;
}
```

Thus, the assignment statement containing the call to the hyp() function now essentially becomes

```
hypotenuse = 250.0;
```

and the value of the hypotenuse variable becomes 250.0, which we can visualize as

![](bbox=[0.395, 0.733, 0.605, 0.783])

As a result, when the next statement is performed,

```
println("Hypotenuse: " + hypotenuse);
```

we see the same output of the hypotenuse to the console as before:

```
Hypotenuse: 250.0
```