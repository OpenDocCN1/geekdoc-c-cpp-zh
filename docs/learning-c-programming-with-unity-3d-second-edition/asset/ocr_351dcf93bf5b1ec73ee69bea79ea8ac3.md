It's possible to test out various test cases using comments to allow you to pick and choose between different statements. In the above code fragment, we've got someInt declared three different ways. Depending on which line is left un-commented we can choose between different values. We can leave another comment on the line after the statement, reminding us what the result was. For covering an entire section of code it's easier to use the /* */ form of commenting.

```
void AnotherFunction()
{
    int someInt = 0; //I print 0 through 10
    //int someInt = 3;//starts at 3
    //int someInt = 11;//this won't work, so leave me out.
    //trying out new code here

    for (int i = 0; i < 5; i++) {
        System.Console.WriteLine(someInt);
    }

    /*The code below will do the same thing.
    while(someInt < 10) {
        System.Console.WriteLine(someInt);
        someInt++;
    }
    */
}
```

In the above code, we've commented out the while loop following the for loop which accomplishes the same task. In this way we can easily switch between the two different loops by switching which loop is commented out. Programmers often leave sections of code in their functions commented out so they verify the validity of the new code they've added in. The /* */ notation for comments can also be used in smaller places. Anytime the // notation appears everything on the same line is commented out. Using the /* */ notation we can hide a segment of a line of code.

```
void InLineComment()
{
    int someInt = 0;

    while (someInt </*10*/100)
    {
        System.Console.WriteLine(someInt);
        someInt++;
    }
}
```

For instance, we can hide the 10 in the while loop and replace it with another number altogether. The /*10*/ is hidden from the computer so the 100 is the only part of the condition that's seen by the computer. This can easily get a bit uglier as a single statement can begin to stretch out and become unreadable.

```
Vector3/* this is the x variable */1.0f,
2.0f/* <- that was the Y variable*/,
/* the z */3.0f/*variable is here*/);
```

Although the above code is perfectly valid, it's not recommended that something like this appear in your code. When mixing in too many comments a simple declaration can get ugly.