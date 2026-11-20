
## 8.14 Continuing on Your Own

Where to go from here. You'll want to explore more of the different function calls that are found within .NET and the Unity 3D application programming interfaces. Google and Bing are both great to help search for answers. Also, now that you know a lot of different programmer jargons, you're less likely to be ignored when asking questions on forums.

One of the hardest lessons to learn is less about code and more about time management. The time management I speak of is not the amount of work any given task is going to take. The amount of time your work takes up of your life is more about what I'm speaking of.

After talking to many vets in the games and software industry is the amount of time left after work and dedicated to living away from your keyboard. When first getting into any new topic, it's natural to want to dedicate a large portion of your life to learning more and getting better. However, when this becomes the majority of your life the degradation of your health, it's time to pull back.

Only after experience can one clearly see that overzealous dedication was a mistake. Of course, getting to that point leads to the experience necessary to see where things went wrong, a horrible Catch-22 if there ever was one. Because of this I'll just leave you with a final word of caution to not let your computer take over your life.

Personally I've realized that I don't draw as often as I used to. I appreciate my weekends more, and I'm learning a wider variety of things trying not to focus so heavily on a single topic any more. This comes after realizing that putting your life's work into a single project can all too easily lead to disaster. Though I haven't really had any giant plans crushed by being overfocused, I have seen friends having family problems and personal issues due to lack of a life outside of work.

Anything can happen, and a project can get canceled before it sees the light of day. The end result can be months or worse yet years invested into a lost cause. Nothing is worse than walking away from a gigantic project with nothing to show for your work.

The games industry is volatile; it's filled with politics and instability. The more you know, the easier it is to remain relevant. The more skills you have, the wider your opportunities. Eventually, once you've accumulated enough skill, it's time to work on personal projects that mean more to you.

## Stuff We Couldn't Cover

Right now, Unity 3D is limited to older versions of the C# library. Today, C# is in its fifth version and it's continuing to grow. Not all features added to C# are allowed in Unity 3D for reasons of security or platform compatibility. When C# is compiled into other platforms, such as iOS or Android, many of the tricks we discussed don't exist. The desktop environment is still the more powerful, not just because of the central processing unit and the graphics processing unit. As of today, the operating system (OS) of a desktop still has plenty more ability than that of a mobile OS. Some features in C# are limited to specific OS or hardware features. Some features are tied to specific dynamic link libraries (DLLs) provided by third-party developers. Whenever a new feature is introduced, there's always someone willing to describe how it's used. These tutorials assume that you're already familiar with C# and are interested in how the new feature is used in this context. At this point, you should be able to approach these new features and understand their context. It's unfortunate that many online learning resources assume that you're already familiar with general programming features; at least now, you are.

### 9.1 The Extern and Unsafe Keywords

With Unity 3D, we're limited to the types of code we're able to use in C#. The free version of the engine disallows the use of external DLLs, and without them, some of the keywords become rather pointless. The extern keyword is specifically used to point a function at the contents of a DLL. Another tricky element that wasn't covered here is unsafe code. Unfortunately, C# in Unity 3D only allows the use of the unsafe keyword, in Unity 3D Pro. This feature allows for more direct access to locations in memory and is disallowed in mobile and web builds of a Unity 3D game, as it can lead to security breaches in your computer's memory.

### 9.2 Dynamic

We've used var, but there's also a keyword dynamic. How is this different? The dynamic keyword is intended to allow for more compatibility with different systems. It works in many ways the same as var.

### 9.2.1 Dynamic versus Var

When we are unsure of the type we're going to get from unboxing an object, we need to use var to store the resulting type. In other words, if we use var objects = GameObject.FindObjectsOfType(), we may find a large variety of different objects. The following code shows what the above function returns.

```
void Start ()
{
    var objects = GameObject.FindObjectsOfType(typeof(Object));
    Debug.Log(objects.GetType());
}
```

This statement prints the following output to the Console panel:

```
UnityEngine.Object[]
```

This statement means that objects is a UnityEngine.Object[] or an array of Unity 3D objects. This then means that objects becomes a UnityEngine.Object[] type once it's assigned. If we change Object to GameObject, var objects is now of type UnityEngine.GameObject[] when it's checked.

Now var objects has a type that can't be changed any more. The following code will throw an error:

```
void Start () {
    var objects = GameObject.FindObjectsOfType(typeof(GameObject));
    Debug.Log(objects);
    objects = 1;//assign var objects an int
}
```

As soon as we make this change, Unity 3D shows us the following error:

```
Assets/MyDynamic.cs(10,17): error CS0029: Cannot implicitly convert type 'int' to 'UnityEngine.Object[]'
```

Therefore, objects = 1; throws an error, telling us that int isn't a UnityEngine.Object[]; and it's right. Once a var gets assigned, that variable becomes the type it's been assigned to. However, we can do something more with dynamic.

```
void Start () {
    var objects = GameObject.FindObjectsOfType(typeof(GameObject));
    Debug.Log(objects);
    dynamic d = objects;
    d = 1;
}
```

The first thing we do is assign dynamic d to objects, making d a UnityEngine.Object[]. Then, we make a new assignment with d = 1, which changes the type from GameObject[] to int. The var would immediately raise an error; however, d isn't going to raise an error. dynamic variables can be changed any time they need to, even after an initial assignment.

If we're doing a lot of boxing and unboxing of various different types, we usually use var. The var and dynamic keywords are different, based on when the variable is turned into the type that's being used.

This means that you can assign d to a class and do something like d.DoSomething(); and call a function in the class assigned to the dynamic variable. Often, dynamic types aren't as useful, as they begin to break the strong type principles of C#. If every variable were dynamic, many problems could arise when the compiler tries to interpret your code. Not all operators work on all different data types. With dynamic data it becomes more difficult to catch data type mismatches before using them in an expression.

As yet, the dynamic type hasn't fully integrated into Unity 3D and breaks in many cases. Assigning anything to d after this case throws an error.

```
Internal compiler error. See the console log for more information. output was:error CS0518: The predefined type 'System.Runtime.CompilerServices.CallSite' is not defined or imported
error CS0518: The predefined type 'System.Runtime.CompilerServices.CallSite' is not defined or imported
```

Not all of the features in the latest version of .NET have been incorporated into the Unity 3D version of Mono.

There are several bitwise operators which we didn't cover: the coalesce operator ?? that is used for dealing with null variables; the operators bitwise left assignment, <<= and the bitwise right assignment, >>= that are used for shift assignments; and the bitwise or, |= and bitwise xor, ^=, which are similar to xor and are assigned at the same time.

We couldn't cover everything in much detail, and there's still a lot left to learn. At least now, we can browse a bookstore's shelf of programming books and pick out more reading material and continue to learn. Of course, we shouldn't just read books; the best way to learn is to do.

Learning by doing, testing, and playing is the best experience anyone can have. To start a project and find problems that might be easy or tough to solve is all a part of the experience. When things get too difficult, start over using a different approach. Never let a single problem keep you from learning. Start something else and see how far you get.

Start and complete enough projects; eventually you'll finish one.
