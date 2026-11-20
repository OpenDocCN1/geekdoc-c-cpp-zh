When this class is attached to the Main Camera in the scene and the Play in the Editor button is pressed, we will see the following in Unity 3D. Notice entries for Position in Transform roll out in Inspector.

![](bbox=[0.102, 0.142, 0.895, 0.432])

The declaration and initialization of a new vector requires an extra step. For instance, this situation can be translated into English as follows: “I’m making a new Vector3, and I’m naming it to vector. Then I’m assigning the x, y, and z to 1, 2, and 3. Then, I’m setting the position in the Transform component to “vector.” Likewise, the shorter version could simply be “I’m setting the Position in the Transform component to a Vector3, with x, y, and z set to 1.0f, 2.0f, and 3.0f.”

NOTE: Natural language programming, like the English translation above, has been tried before. However, the compiler’s job would be both to interpret and translate English into byte code, and this has proven to be quite tricky. Interpretation of English is part intuition and part assumption. Neither of these abilities can be easily programmed into software to work consistently and perfectly predictably.

Various ways to program computers using different formatting options to make code more human readable have been tried many times. In the end, the formatting almost always ends up using more and more keywords, which restrains the programmer, by taking away the options and freedoms that are allowed when fewer rules are applied.

You can also use an initialized vector without assigning it to a variable name first. This is perfectly valid; when Position in the object’s Transform component is set, it’s automatically assigned a Vector3 that’s created just for the position.

```
void Start ()
{
    transform.position = new Vector3(1, 2, 3);
}
```

Once a new class has been initialized, you can modify the individual variables found inside of the Vector3 class. A variable found in a class is referred to as a member variable of the class. We’ll go into more detail in Section 6.3.2 about what sort of variables and functions can be found in a class that