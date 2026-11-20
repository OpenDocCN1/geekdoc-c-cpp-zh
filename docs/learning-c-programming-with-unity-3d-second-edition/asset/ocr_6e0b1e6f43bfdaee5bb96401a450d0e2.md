The AssignSomeInt(int someInt) function has no errors, and the project builds. The expectation is that someInt will be assigned the value that was coming into the function through the parameter. However, we get a different result.

```
private void Start()
{
    Debug.Log(someInt); // 0
    AssignSomeInt(3);
    Debug.Log(someInt); // still 0?
}
```

If we use this to assign sometInt in the Start() function we get the Log output of 0 both before and after using the function. Hover over the assignment in the AssignSomeInt function and you'll observe the message "Assignment made to same variable; did you mean to assign something else?" To solve this problem, we'll look at the simple solution.

```
void AssignThisSomeInt(int someInt)
{
    this.someInt = someInt;
}
```

This assigns the class scoped someInt the value of the incoming parameter someInt. This is because in the function AssignThisSomeInt, where we assign the parameter someInt variable this.someInt. Without the keyword this, the local scope of the function overrides the class scope use of someInt.

# 4.9.2 When This Is Necessary

With the addition of the keyword this to the function above, we can specify which version of the someInt variable we're talking about. It's easy to avoid the requirement of the this keyword. Simply use unique parameter names from the class's variables and you won't need to use the this keyword.

There is no unexpected behavior if we superfluously use the this keyword anytime we want to.

```
void AssignThisInt(int i)
{
    this.someInt = i;
}
```

The use of this can help make the code more readable. In a complex class where we have many different variables and functions, it sometimes helps to clarify if the variable being assigned is something local to the function we're reading or if the variable is a class scoped variable. Using this we can be sure that the variable is assigned to a class variable, and not something only in the function.

Getting into something somewhat obscure, but worth mentioning is self-referencing. In some cases, an object may need to look to itself as a variable. To do this you'd have an object store itself as a variable.