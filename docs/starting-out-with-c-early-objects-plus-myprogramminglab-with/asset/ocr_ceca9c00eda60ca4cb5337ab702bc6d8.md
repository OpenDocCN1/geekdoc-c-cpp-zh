This function displays the string "This is a recursive function.\n", and then calls itself. Each time it calls itself, the cycle is repeated. Can you see a problem with the function? There's no way to stop the recursive calls. This function is like an infinite loop because there is no code to stop it from repeating.

To be useful, a recursive function must have a way of controlling the number of recursive calls. The following is a modification of the message function. It passes an integer argument that holds the number of times the function is to call itself.

```
void message(int times)
{
    if (times > 0)
    {
        cout << "This is a recursive function.\n";
        message(times - 1);
    }
}
```

This function contains an if statement that controls the recursion. As long as the times argument is greater than zero, it will display the message and call itself again. Each time it calls itself, it passes times - 1 as the argument. For example, let's say a program calls the function with the following statement:
message(3);

The argument, 3, will cause the function to be called four times. The first time the function is called, the if statement will display the message and call itself with 2 as the argument. Figure 14-1 illustrates this.

# Figure 14-1

![](bbox=[0.35, 0.56, 0.65, 0.76])

The diagram in Figure 14-1 illustrates two separate calls of the message function. Each time the function is called, a new instance of the times parameter is created in memory. The first time the function is called, the times parameter is set to 3. When the function calls itself, a new instance of times is created, and the value 2 is passed into it. This cycle repeats until zero is passed to the function. This is illustrated in Figure 14-2.

As you can see from Figure 14-2, the function will be called four times, so the depth of recursion is four. When the function reaches the fourth call, the times parameter will be set to 0. At that point, the if statement will stop the recursive chain of calls, and the