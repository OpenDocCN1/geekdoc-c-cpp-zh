
Within the Start() function is a while loop. The while() loop can use both ClassInt and myInt. The following Update() function can see ClassInt but not myInt, which exists in the Start() function. The variable ClassInt was declared in the class scope, whereas the myInt variable was only declared inside of the Start() function's scope and isn't accessible outside of the Start() function.

### 4.8.3 Blank Scope

Blank Scope is obscure and not often used, but worth mentioning. Curly braces are used to encapsulate code, we've observed plenty of how that works with classes and functions. However, a pair of curly braces can encapsulate code without a specific reason.

```
void BlankScope()
{
    int a = 0;
    {
        int b;
        Debug.Log(a);
    }
    Debug.Log(b);
}
```

In the code above, we have a function named BlankScope but there's also a pair of curly braces where int b; has been declared. This is called a blank scope. The Debug.Log(b); cannot see int b outside of the blank scope. This does help in cases where working on a particularly tricky code might require some isolation.

```
{
    int b = 0;
    Debug.Log(b);
}
{
    int b = 1;
    Debug.Log(b);
}
```

With blank scope you can declare variables with identifiers that were already used elsewhere in the code. If you were testing out different algorithms you might want to use blank scope to isolate different ideas. If you're using blank scope you're also able to fold code bracketed by the curly braces.

```
{
    Debug.Log("blank scope...");
}// put a label of what the code is doing here.
```

One clever trick is to put a comment at the bottom of the curly braces.

![](img/c2d973d966e3bd0374c67db0671bafd0_170_0.png)

With the comment at the bottom, when your code is folded it will have a title so you can identify what the code does. Organizing your code is something that comes after quite a lot of practice. Eventually you'll end up coming up with schemes of your own to help keep your code organized. No suggestions on how to organize code have been made. Tools and systems have been introduced, but no style has been recommended. I'll leave the specific style up to you to make your own decisions on.

### 4.8.4 What We've Learned

Encapsulation describes a system by which a variable's scope is defined. Depending on where a variable is declared, the scope of the variable changes. Encapsulation prevents variables from overlapping when they're used. Encapsulation, therefore, allows one function to operate independently from another function without our needing to worry about a variable's name being reused.

We'll cover more situations where scope becomes a useful tool to help classes message one another. Encapsulation and scope define a major principle of object oriented programming, and understanding this concept is important to learning how to write C#.

## 4.9 This

What happens when a class needs to refer to objects in itself? In most cases, a class can use its own properties and fields and not get confused what variable is being referred to. For instance, we can take a look at a basic class that has the following.

```
int someInt = 0;
void AssignInt(int i)
{
    someInt = i;
}
```

Here, we have someInt defined at the class scope. We have a function that assigns the someInt to i. There are no problems with this setup. On the other hand, should the AssignInt be modified to look like the following:

### 4.9.1 A Basic Example

In the KeywordThis Scene open the KeywordThis script found on the KeywordThis object. Looking at the AssignInt function, there's no confusion with the assignment of someInt. The situation changes when the parameter name in AssignInt changes to someInt.

```
void AssignSomeInt(int someInt)
{
    someInt = someInt;
}
```

The AssignSomeInt(int someInt) function has no errors, and the project builds. The expectation is that someInt will be assigned the value that was coming into the function through the parameter. However, we get a different result.

```
private void Start()
{
    Debug.Log(someInt); // 0
    AssignSomeInt(3);
    Debug.Log(someInt); // still 0?
}
```

If we use this to assign someInt in the Start() function we get the Log output of 0 both before and after using the function. Hover over the assignment in the AssignSomeInt function and you'll observe the message "Assignment made to same variable; did you mean to assign something else?" To solve this problem, we'll look at the simple solution.

```
void AssignThisSomeInt(int someInt)
{
    this.someInt = someInt;
}
```

This assigns the class scoped someInt the value of the incoming parameter someInt. This is because in the function AssignThisSomeInt, where we assign the parameter someInt variable this.someInt. Without the keyword this, the local scope of the function overrides the class scope use of someInt.

### 4.9.2 When This Is Necessary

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

```
class ThisThing
{
    ThisThing myThing;
    public void AssignThing()
    {
        myThing = this;
    }
}
```

```
void AssignAThingToItself()
{
    ThisThing thing = new ThisThing();
    thing.AssignThing();
}
```

The example above shows a class called `ThisThing`. Inside of it there's a variable declaration called `myThing` that's the same type as itself. To assign the class itself to the `myThing` variable there's a function called `AssignThing()` where the contents of that function assigns this to `myThing`.

The function `AssignAThingToItself()` executes the code and creates a thing and has it assign itself to the `myThing` variable. With some data types where objects need to reference to both themselves and similar components we'll create what's called a linked list. One of the components of a linked list is being able to reference itself among other objects it might be linked to.

We may be jumping ahead into some complex data structures, so we'll hold off more complex subjects for now. It's not too common for an object needing to reference itself in this way, but C# lets you do it.

### 4.9.3 What We've Learned

In general, this is a somewhat awkward keyword. The necessity of using the keyword `this` arises in very few use cases.

When naming variables and functions, it's best to keep to a consistent pattern. In general, many people use longer names at the class scope. For instance, the following code uses a pattern of shorter and shorter variable names depending on the variable's scope:

```
class MyClass
{
    int MyInt;
    void MyFunction(int mInt)
    {
        int m = mInt;
        MyInt = m;
    }
}
```

At the scope of the entire class the int is MyInt. Within the function MyFunction in MyClass a local variable visible to MyFunction in the argument list is called mInt. The variable defined inside of the function is simply m.

There are obvious limitations to using a convention like shortening variable names. It's very easy to run out of letters and end up with unclear variable names, but it's a simple place to get started.

This isn't a common practice convention by any means; it's one that I've personally become used to using. These sorts of personal conventions are something that everyone needs to invent for his or her individual use. I'd expect you to find your own convention for naming variables.

The flexibility of C# allows everyone to have a personal style of writing code. Identifiers aren't the only place where one can find self-expression through code. Another way to express one's self through code is deciding to use a for-while or do-while loop. Both can be used for the very similar tasks, but the decision is ultimately left to the programmer writing the code.

For any reason should you feel like you prefer one method over another you should follow your own intuition and write how you like to. Programming is a creative process and writing expressive code is a process just like any other form of art.

## 4.10 Building a Game—Part 2

Previously we worked to get at a little robot character moving with a point and click system. Unity 3D allows us to attach more than one script to a GameObject in a scene. The additional components attached to the game object append additional behaviors.

An entity with behaviors is a conceptual relationship or Entity Component Model. Programmers, like scientists, use categorization to classify work. Words like Domain Driven Design (DDD), or Model-View-ViewModel (MVVM), or Component Object Model (COM) are techniques. Design patterns are intended to help organize what classes contain what functions and where to store data.

Most game engines, Unity 3D included, follow the Entity Component Model where an object in the scene has various components attached to it. The components include sounds, particle effects, 3D models, and so forth. Each component can in turn, also have more components attached to them. Weapons can have sounds effects and models which are then attached to a character. Where the division of work splits a component into multiple parts is dependent on the engineer coming up with the systems that drive the game. Split things up too small and you've got numerous classes with different interfaces and functions that can be confusing. Too few components and classes can grow into large masses of complex code.

Decisions like when to split a class into multiple components only comes with experience. After writing a few different games, the natural lines of delineation between components becomes more apparent. We have yet to write one game, though, so let's get back to that.

If we want to add some shooting behavior to our character, we should use the right mouse button. The previous exercise used the left mouse button to tell the character to move toward the mouse position. Lots of projectiles are more fun than one so right click down should start shooting a bunch of projectiles at the mouse point and when we release the shooting stops.

We should also have some targets to shoot at, so we'll also want to have a system to pop up something to shoot at. When the targets take enough hits, we'll have them explode and go away. This means we'll need to build some sort of target damage system.

### 4.10.1 Additional Components

Layers of behaviors added to an entity in a scene makes creating complex behavior easier. The alternative is to create a single script that manages every entity in the scene at once. Let's avoid that and write a system to allow our little guy some target practice.
