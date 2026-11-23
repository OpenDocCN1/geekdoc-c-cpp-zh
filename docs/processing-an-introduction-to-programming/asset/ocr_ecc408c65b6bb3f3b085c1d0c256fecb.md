Also, an error message appears in the Message Area:

# Type mismatch, “float” does not match with “int”

Can you guess why we are receiving this underlining and error message? The division operation with float operands does eliminate the problem of integer division, because it produces a result that is a float value:

```
side = width * (3.0 / 4.0);
   [0.75]
```

Thus, when the value in the width variable is retrieved,

```
side = width * 0.75;
   int 100 -> width
```

the multiplication operation becomes

```
side = (100 * 0.75);
```

However, remember that whenever even one of the operands is of type float, the result of that arithmetic operation is also of type float. Thus, the current multiplication operation produces a float value, 75.0, as its result, so our assignment statement essentially becomes

```
side = (75.0);
```

We now have a type mismatch. The resulting float value, 75.0, cannot be stored in side, a variable of type int. We can visualize the type mismatch in this assignment operation as

```
side = (75.0);
   (int) side (float) 75.0
```

One way that we can resolve this type mismatch is by changing the declared type of the side variable from int to float :

```
float side;
side = width * (3.0 / 4.0);
rect(0, 0, side, side);
println(side);
```

Now, side is a variable that can store a float value. We can visualize this variable as

```
float
[ side ]
```