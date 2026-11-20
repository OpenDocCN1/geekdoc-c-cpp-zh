The unary operator ++ works the same as the long-hand version from the previous statement. When you run the game you can watch the counter value update in the Inspector panel in Unity 3D. After only a few seconds, you can see the counter running up very quickly. Each time the Update() function is called, the counter is incremented by 1.

![](bbox=[0.255, 0.185, 0.745, 0.26])

Another unary operator is the --, which decrements a value rather than increments. Replace ++ with -- and you can watch the counter running down into negative numbers. Each one of these has important uses.

# 4.12.2 While

If we want to run a specific statement more than once in a loop, we need another method. To do this, C# comes with another couple of keywords, while and for. The while() statement is somewhat easier to use. It needs only one bool argument to determine if it should continue to execute.

This statement is somewhat like the if() statement, only that Unity 3D returns to the start of the while() statement checks if the contained statement is true and repeats the code block again.

```
void Update ()
{
    while (counter < 10)
    {
        Debug.Log(counter);
        counter++;
    }
}
```

We start again with public int counter. The while() loop checks if the counter is less than 10. While the counter is less than 10, then we run the contents of the while statement that increments the counter. Once the counter is larger then 10, the while statement doesn't evaluate its contents. As a programmer you may say, the while loop's code block will not be executed.

There is one danger using while statements. If the while statement remains true, it will not stop. In this case, it means that the Update() function will not finish and the game will freeze on the frame until while(false). This also means that any input into Unity 3D will respond very slowly as it's still waiting for the Update() function to end. We'll observe how runaway loops behave later in this chapter.

One important observation to make is that counter++ lives inside the while with the above code sample. This means that the Update() no longer increments the counter value. The while loop increments the value.