that is not what Unity is expecting. For example, the method mySecondMethod, described in the next code snippet, is expecting a String value for its parameter; so, if you pass an integer value instead, an error will be generated.

```
void mySecondFunction(string name)
{
     print ("Hello, your name is "+name);
}
mySecondFunction("John");//this is correct
mySecondFunction(10);//this will trigger an error
```

+   * Expecting } found ... This error is due to the fact that you may have forgotten to either close or open curly brackets. This can be the case for conditional statements or functions. To avoid this issue, there is a trick (or best practice) that you can use: you can ensure that you indent your code so that corresponding opening and closing brackets are at the same level. In the next example, you can see that the brackets corresponding to the start and end of the method testBrackets are indented at the same level, and so are the brackets for each of the conditional statements within this function. By indenting your code (using several spaces or tabulation, you can make sure that your code is clear and that missing curly brackets are easier to spot.

```
Void testBrackets()
{
     if (myVar == 2)
     {
          print ("Hello World");
          myVar = 4;
     }
     else
     {
     }
}
```

Sometimes, although the syntax of your code is correct and does not yield any error in the Console window, it looks like nothing is happening; in other words, it looks like the code, and especially the methods that you have created do not work. This is bound to happen as you create your first scripts. It can be quite frustrating (and I have been there :-)) because, in this case, Unity will not let us know where the error is. However, there is a succession of checks that you can perform to ensure that this does not happen; so you could check the following:

+   * The script that you have written has been saved.
+   * The script has no errors.
+   * The script is attached to an object.

+   * If the script is indeed attached to an object and you are using a built-in method that depends on the type of object it is attached to, make sure that the script is linked to the correct object. For example, if your script is using the built-in method