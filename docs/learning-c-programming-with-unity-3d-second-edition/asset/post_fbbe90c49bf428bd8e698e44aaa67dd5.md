
int myInt = 1;

void Start ()
{
    Debug.Log(myInt);
}

void Update ()
{
    Debug.Log(myInt);
}

Placement of a variable at the class scope has little effect on where it's used. The code above can be rearranged easily. The code below will behave the same as the code above.

```
void Start ()
{
    Debug.Log(myInt);
}

void Update ()
{
    Debug.Log(myInt);
}

int myInt = 1;
```

The functions and variables act in the same way, irrespective of where they appear in the class. However, class scope is easy to override with other variables of the same name. This is called variable collision, the effects of which you should be aware of, as discussed in Section 7.4.

```
int myInt = 2;
Debug.Log(myInt);
```

![](img/c2d973d966e3bd0374c67db0671bafd0_165_0.png)

If we declare a variable of the same name in more than one place then it will be overridden by the newest version of our variable. If you were to run this script in your scene, you'd have the Console printout 2 because of the line that preceded the print function call.

There are problems with how variables can collide with one another. And the best way to avoid this problem would be to come up with good names for your variables. What happens if we try to use both versions of myInt?

```
Debug.Log(myInt);
int myInt = 2; // stomps on class scoped myInt
Debug.Log(myInt);
```

The scope in which the new myInt declaration appears wipes out the existence of myInt defined at the class scope. The result of such a declaration will be an error: "A local variable myInt cannot be used before it is declared." You may have expected the first print function to print out the class scope version of myInt, but this isn't the case.

Variables named at the class scope still exist even if you reuse the name with new variables named in a function. The word "this" is a keyword. If "this" precedes a variable, C# understands to use the variable named in the class scope and not the variable named in the function scope.

```
Debug.Log(this.myInt);
int myInt = 2; // stomps on class scoped myInt
Debug.Log(myInt);
```

By creating an myInt inside of the Start() function in your class you have effectively hidden the class scoped myInt from the function. Although it can be accessed as this.myInt, the function scoped version of myInt in the function takes precedent.

This example should also highlight that a variable can be used only after it's been initialized. This is a situation best avoided, so it's good to remember that variable names you've used so you don't use them again.

To elaborate, a function starts from the first curly brace ( { ) and computes one line at a time, working its way from the top, moving toward the bottom until it hits the closing curly brace ( } ). An error occurs if a variable is used in a statement before the variable is declared.

```
int myInt = 1;
float myInt = 1; //nope.
```

Something that might be obvious but should be mentioned is the fact that you can't reuse a variable name. Even if the second variable is a different type, we'll get the following error in MonoDevelop explaining our error.

Another effect of creating a variable inside of a function is the fact that another function can't see what's going on. In the following code we declare a StartInt in the Start() function. After that we try to use it again in the Update() function, which results in an error.

```
void Start ()
{
    int declaredInStart = 1;
    Debug.Log(declaredInStart);
}
```

```
void Update ()
{
    Debug.Log(declaredInStart);
}
```

C# is telling us that we can't use a variable before it's declared. Of course, we did declare it once, but that was in a different function. The Update() function can't see inside of the Start() function to find the declaredInStart variable declared in the Start() function.

You'll have to keep this in mind once you start writing your own functions. There are two common ways to work with declaring variables. The first is to place all your variables at the top of the function.

This way you ensure that everything you may need to use is already declared before you need them. The second method is to declare the variable just before it's needed.

```
int firstInt = 100;
int secondInt = 200;
Debug.Log(firstInt);
Debug.Log(secondInt);
```

In this case, we're being very clear inside of this function about what variables we may use. For short functions this can sometimes be a lot easier to deal with. You can easily sort your variables and change their values in one place. It's also easier to check if you're accidentally reusing a variable's name.

```
int thirdInt = 300;
Debug.Log(thirdInt);
int fourthInt = 400;
Debug.Log(fourthInt);
```

In this second case, we're using the variable only after it's created. When writing long functions you may find the second method a bit more clear as you can group your variables together near the logic and functions that will be using them.

This is a small example of code style. When reading someone else's code, you'll have to figure out how they think. In some cases, it's best to try to match the style of existing code. However, when you're writing everything on your own, it's best to keep to your own style and decide how you want to arrange your code.

If we declare a variable at the class scope, all functions inside of the class can see, and access, that variable. Once inside of a function, any new variables that are declared are visible only to that function. Some statements can declare variables as well, and those variables are visible only inside of the statement they are declared. Once we get to know about more statements, we'll see how they work, but we'll need to keep scope in mind when we get there.

## 4.8.2 Function Scope

Variables often live an ephemeral life. Some variables exist only over a few lines of code. Variables may come into existence only for the moment a function starts and then disappear when the function is done. Variables in the class scope exist for as long as the class exists. The life of the variable depends on where it's created.

In a previous exercise, we focused on declaring variables and showing them in the Unity 3D's Inspector panel. Then we observed when variables need to be declared to be used without any errors. The placement and public keywords were necessary to expose the variables to the Unity 3D editor.

The public keyword can be used only at the class scope. This is called class scope as the variable is visible to all of the functions found within the class. Making the variable public means that any other class that can see this class can then also have access to the variable as well. We'll go into more detail on what this means and how it's used in a bit.

```
void SomeFunction()
{
   public int fifthInt;
}
```

Adding the public int within the a function will produce an error. You're not allowed to elevate a variable to the class scope from inside of a function. Visual Studio will not give you the most informative error message, but Unity will have a different message for you. `Unexpected symbol "public";` the reason is that variables within a function cannot be made accessible outside of the function.

![](img/c2d973d966e3bd0374c67db0671bafd0_168_0.png)

There are systems in C# to make data within a function accessible, but using the keyword `public` is not it. We'll look into how that's done in Section 6.1. A variable declared inside of a function exists only as the function is used. The functions declared in the class also are a part of the class scope, and at the same level as the variables declared at the class scope level. If a function in a class is preceded by the `public` keyword, it's accessible by name, just like a variable. Without the `public` keyword the function will remain hidden. We'll make use of `public` functions in Section 6.3.2, but it's important to know that a function can be made publicly available, like variables.

Referring to the Scope script created for this chapter, we're going to make use of the functions given to us by the programmers at Unity 3D. The location of a variable in code changes where it can be seen from and how it can be used.

As noted, limiting accessibility of any variable is called encapsulation. The curly braces, {}, and parentheses, (), have a specific context. This context can keep their contents hidden from other sections of code. This means that `Start()` can have one value for myInt, and if you use a different myInt in `Update()`, it will not be affected by the myInt in `Start()`.

![](img/c2d973d966e3bd0374c67db0671bafd0_168_1.png)

If we look at the above figure we can visualize how scope is divided. The outer box represents who can see `ClassInt`. Within the `Start()` function we have a `StartInt` that only exists within the `Start()` function. The same is repeated for the `UpdateInt`, found only in the `Update()` function. This means that `Start()` can use both `ClassInt` and `StartInt` but not `UpdateInt`. Likewise, `Update()` can see `ClassInt` and `UpdateInt` but not `StartInt`.

In the diagram below the boxes represent different levels of scope.

![](img/c2d973d966e3bd0374c67db0671bafd0_168_2.png)
