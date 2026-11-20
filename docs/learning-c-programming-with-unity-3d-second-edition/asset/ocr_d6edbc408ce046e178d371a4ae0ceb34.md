![](bbox=[0.18, 0.09, 0.83, 0.49])

# ## 6.19.3 What We've Learned

In Section 6.18, we covered the `out` keyword, and here we learned the `ref` keyword. Values coming in to a parameter using the `out` keyword are not initialized with any value.

```
```csharp
void OutFunction(out int outValue)
{
    outValue++;
    /* the above doesn't work since *
     * it assumes outValue already  *
     * has a value.                 */
}
```
```

In much the same way you're not able to increment an int that has no assigned value.

```
```csharp
int noValue;
noValue++;
/* works the same way, you can't   *
 * increment an int that has no value *
 * assigned yet.                      *
 */
```
```

With no value to increment in the int, you're not able to add 1 to nothing. That being the case though you're able to assign a value to the outValue and pass that along to the variable given to that parameter. Assuming of course that the types match.