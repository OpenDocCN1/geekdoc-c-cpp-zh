
is the reason why we overwrite these methods for the class TestCode (inherited from so that the Start method actually displays some information.

There are obviously more concepts linked to inheritance; however, the information provided in this section should get you started easily. For more information on inheritance in C#, you can look at the official

## Methods

Methods or functions can be compared to a friend or colleague to whom you gently ask to perform a task, based on specific instructions, and to return the information to you then. For example, you could ask your friend the following: you please tell me when I will be celebrating my 20th birthday given that I was born in So you give your friend (who is good at Math :-)) the information (date of birth) and s/he will calculate the year of your 20th birthday and give this information back to you. So in other words, your friend will be given an input (i.e., the date of birth) and return an output (i.e., the year of your 20th birthday). Methods work exactly this way: they are given information (and sometimes not), perform an action, and then (sometimes, if needed) return information back.

In programming terms, a method (or function) is a block of instructions that performs a set of actions. It is executed when invoked (or put more simply from the script, or when an event occurs (e.g., the player has clicked on a button or the player collides with an object; we will see more about events in the next section). As for member variables, member functions or methods are declared and they can also be called.

Methods are very useful because once the code for a method has been created, it can be called several times without the need to re-write the same code over and over again. Also, because methods can take parameters, a method can process these parameters and produce or return information accordingly; in other words, they can perform different actions and produce different information based on the input. As a result, methods can do one or all of the following:

- Perform an action.
- Return a result.
- Take parameters and process them.

A method has a syntax and can be declared as follows (in at least two ways).

```
AccessType typeOfdataReturned nameOfTheFunction ()
{
Perform actions here...
}
```

OR

```
AccessType typeOfDataReturned nameOfTheFunction ()
{
Perform actions here...
}
```

Let's look at the following method for instance.

```
public int calculateSum(int a, int b)
{
return (a+b);
}
```

In the previous code:

The method is public, there are no access restrictions.

The method will return an integer.

The name of the method is calculateSum.

The method takes two arguments (i.e., integer parameters).
The method returns the sum of the two parameters passed (the parameters are referred to as a and b within this method).

A method can be called using the () operator, as follows:

```
nameOfTheFunction1();
```

```
nameOfTheFunction2(value);
```

```
int test = nameOfTheFunction3(value);
```

In the previous code, a method is called with no parameter (line 1), or with a parameter (line 2). In the third example (line 3), a variable called test will be set with the value returned by the method

You may, and we will get to this later, have different methods in a class with the exact same name but that take different types of parameters. This is often referred as polymorphism, as the method literally takes different forms and can process information differently based on the information (e.g., type of data) provided.

## Accessing methods and access modifiers

As we have seen previously, in C# there are different types of access modifiers. These modifiers specify from where a method can be called and can be public (no restricted access), protected (access is limited to the containing class or types derived from this class), internal (access is limited to the current assembly), protected internal (we won’t use this access type in this book), and private (i.e., access is limited to the containing type).

## Common methods

In Unity, there are many methods available by default, and they are called built-in methods. Some of these functions are called when an event occurs. For example:

- called at the start of the scene.
- called every time the screen is refreshed.
- called whenever the First-Person Controller (a built-in controller used to make it possible to navigate through your scene using a first-person view) collides with an object.

As we will see later, because most of your classes will inherit by default from the class they will, by default, include several methods, including Start and Update that you will be able to override (i.e., modify for your own use).

## Scope of variables

Whenever you create a variable in C#, you will need to be aware of the scope and access type of the variable so that you use it where its scope makes it possible for you to do so.

The scope of a variable refers to where you can use this variable in a script. In C#, we usually make the difference between global variables and local

You can compare the term local and global variables to a language that is either local or global. In the first case, the local language will only be used (i.e., spoken) by the locals, whereas the global language will be used (i.e., spoken) and understood by anyone whether they are locals or part of the global community.

When you create a class definition along with member variables, these variables will be seen by any method within your class.

Global variables are variables that can be used anywhere in your script, hence the name global. These variables need to be declared at the start of the script (using the usual declaration syntax) and outside of any method; they can then be used anywhere in the script as illustrated in the next code snippet.

```
class MyBike
{
private int color;
private float speed;
public void accelerate()
{
speed++;
}
}
```

In the previous code we declare the variable speed as a member variable and access it from the method accelerate.

Local variables are declared within a method and are to be used only within this method, hence the term local, because they can only be used locally, as illustrated in the next code snippet.

```
public void Start()
{
int myVar;
myVar = 0;
}
public void Update()
{
int myVar2;
myVar2 = 2;
}
```

In the previous code, myVar is a local variable to the method and can only be used within this function; myVar2 is a local variable to the method and can only be used within this method.

## Events

Throughout this book and in C#, you will read about and use events.

So what are they?

Well, put simply, events can be compared to something that happens at a particular time, and when this event occurs, something (e.g., an action) needs to be done. If we make an analogy with daily activities: when the alarm goes off (event) we can either get-up (action) or decide to go back to sleep. When you receive an email (event), you can decide to read it (action), and then reply to the sender (another action).

In computer terms, it is quite similar, although the events that we will be dealing with will be slightly different. So, we could be waiting for the user to press a key (event) and then move the character accordingly (action), or wait until the user clicks on a button on screen (event) to load a new scene (action).

In Unity, whenever an event occurs, a function (or method) is usually called (the function, in this case, is often referred as a handler, because it “handles” the event). You have then the opportunity to modify this function and add instructions (i.e. statements) that should be followed, should this event occur.

To take the analogy of daily activities: we could write instructions to a friend on a piece of paper, so that, in case someone calls in our absence, the friend knows exactly what to do. So an event handler is basically a set of instructions (usually stored within a function) to be followed in case a particular event occurs.

Sometimes information is passed to this method about the particular event, and sometimes not. For example, when the screen is refreshed the method Update is called. When the game starts (i.e., when a particular script is enabled), the method Start is called. When there is a collision between the player and an object, the method OnControllerColliderHit is called. In this particular case (i.e., collision), an object is usually passed to the method that handles the event so that we get to know more about the other object involved in the collision.

As you can see, there can be a wide range of events in our game, and we will get to that later on. In this book, we will essentially be dealing with the following events:

- when a script is enabled (e.g., start of the scene).
