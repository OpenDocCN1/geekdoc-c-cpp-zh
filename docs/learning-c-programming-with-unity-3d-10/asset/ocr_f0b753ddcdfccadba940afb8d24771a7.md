This also means something as strange looking as

```
void Start () {
    string s = @"this
    that and
    the other";
    Debug.Log(s);
}
```

prints to the console

```
this
that and
the other;
```

Notice that the console output includes all of the characters following the @ symbol. This is allowed because of the verbatim operator. When using Debug.Log(), the verbatim operator can be used to format your strings to include new lines wherever you may need them.

# 5.13.4 String Format

Strings that contain information can easily be created; it's often the case when trying to track the behavior of a creature in the scene.

# 5.13.5 What We've Learned

We're not going to be building any word-processing software within Unity 3D. It's not something that sounds all that fun, and there are better environments for doing that. As far as strings are concerned, we're better off using them as seldom as possible.

Very few game engines dwell on their text-editing features, Unity 3D included. If you're planning on having your player do a great deal of writing and formatting to play your game, then you might have a tough time. For most purposes, like entering character names or setting up a clan name, the string class provided will have you covered.

# 5.14 Combining What We've Learned

We just covered some basic uses of loops. The for and the while loop have similar uses, but the for loop has some additional parameters that can make it more versatile. We also covered some relational, unary, and conditional operators.

Together with if, if else, and else, we've got enough parts together to do some fairly interesting logic tests. We can start to give some interesting behavior to our statements. For instance, we can make the placement of the zombies check for various conditions around in the environment before creating another zombie.

# 5.14.1 Timers

In the Timers project in the Unity 3D projects folder, we'll start with the Example.cs file attached to the Main Camera in the scene. Let's say we want to create a specific number of zombies, but we want to create them one at a time. To do this, we should use a timer; therefore, we should start with that first.

```
void Update ()
{
    print (Time.fixedTime);
}
```