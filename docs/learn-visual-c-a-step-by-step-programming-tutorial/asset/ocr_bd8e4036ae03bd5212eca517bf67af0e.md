# Visual C# Counting

With while and do/while structures, we usually didn’t know, ahead of time, how many times we execute a loop or iterate. If you know how many times you need to iterate on some code, you want to use Visual C# counting. Counting is useful for adding items to a list or perhaps summing a known number of values to find an average.

Visual C# counting is accomplished using the **for** loop: **for (initialization; expression; update)**

```
{
    [process this code]
}
```

The **initialization** step is executed <u>once</u> and is used to initialize a counter variable. The **expression** step is executed <u>before</u> each repetition of the loop. If expression is true, the code is executed; if false, the loop is exited. The **update** step is executed <u>after</u> each loop iteration. It is used to update the counter variable.

Example:

```
for (degrees = 0; degrees <= 360; degrees += 10) {
    // convert to radians
    r = degrees * Math.PI / 180;
    a = Math.Sin(r);
    b = Math.Cos(r);
    c = Math.Tan(r);
}
```

In this example, we compute trigonometric functions for angles from 0 to 360 degrees in increments of 10 degrees. It is assumed that all variables have been properly declared.

Another Example:

```
for (countdown = 10; countdown <= 0; countdown--) {
    timeTextField.setText(String.valueOf(countdown));
}
```

NASA called and asked us to format a text field control to count down from 10 to 0. The loop above accomplishes the task. Note the use of the **decrement** operator.

And, another Example:

```
double[] myValues = new double[100];
sum = 0;
for (int i = 0; i < 100; i++)
```