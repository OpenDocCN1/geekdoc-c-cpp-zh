We should add an argument to the Movement() function. With this we'll add in a simple way to change a variable inside of the Movement() function and maintain the function's portability. Replace the 0.1f value with the name of the argument. This means that anything put into the function's argument list will be duplicated across each statement that uses it.

This means we need to pass in a parameter to the argument list in the Movement() function. We can test by entering a simple float, which is what the Movement() argument list expects.

```
transform.position += Movement(0.2f);
```

This means we're just reducing the number of places a number is being typed. We want to make this number easier to edit and something that can be modified in the editor.

```
public float Speed;
```

Add in a public float so that the Inspector panel can see it. Then add the variable to the Movement()'s parameter list.

![](bbox=[0.245, 0.355, 0.755, 0.935])