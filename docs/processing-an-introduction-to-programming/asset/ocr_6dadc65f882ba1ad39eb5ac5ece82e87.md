```
void setup()
{
  int roll;
  roll = int( random(1, 7) );
  println("Roll: " + roll);
}
```

When we run this program, Processing starts by automatically calling the setup() function once. The statements in the setup() function are then performed in order. Afterward, the performance of the setup() function is complete. Thus, this active mode version of our program works just as the static mode version did, and we see exactly the same kind of output to the console:

Roll: 6

Delete the statements currently inside the curly braces of the setup() function. Then, save the Active program. We will continue working with it in the next section.

# A Closer Look at the setup() Function

Return to the Active program. As we saw in the preceding section, we begin the definition of the setup() function by writing the following:

```
void setup()
{
}
```

Let's look a little more closely at the code we've entered. The first line of the function definition is called the function header.

![](bbox=[0.37, 0.63, 0.62, 0.7])

A function's header always consists of three items of information:

+   1) The type of value that is returned by the function once it has completed its defined actions.

![](bbox=[0.4, 0.81, 0.58, 0.91])