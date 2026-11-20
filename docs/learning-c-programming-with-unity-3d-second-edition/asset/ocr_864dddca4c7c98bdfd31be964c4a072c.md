# 7.13.3 What We've Learned

This has been a pretty heavy chapter about implementing the IEnumerator and IEnumerable interface. It's great practice and it's important to know how to go about implementing an interface from the C# library.

There are many cool tricks that can be added to your classes to make them more feature complete. This does require more thought and time, but in the end your classes will be more useful to the rest of the team of programmers you might be working with.

When to decide to implement one of these programming features is up to you and your team. Sometimes adding a feature might make a simple class too complex. If you're fine with using simple code to avoid the complexity, then you're free to do so. Thankfully, C# allows you to do pretty much anything that's allowed within the language. There aren't any hard and fast rules in the language that limit how it's used.

Interfaces not only tell you what is expected out of your class but also how to get it done. You're allowed to provide the data in any way you feel fit, but it's important to not provide something to start testing with.

On your own you should figure out how to add and remove items in a dynamic array in the IZombieEnumerator. You've implemented the required functions and properties to make the IEnumerator interface happy, but there's nothing limiting you from adding more features to the class beyond the IEnumerator interface.

# 7.14 Generics

When you create a new data structure, you're creating a strict organization and naming of your new data. This begins to run into problems when you need to make small modifications to that structure to suit multiple tasks. As your project gets more complex, your data will become more complex as well.

Thankfully as of C# version 2.0, generics were included to make data flow a bit more easily. In Unity 3D, we get used to doing casts with the following syntax where (float) takes the int 1 and converts it into the expected type to assign to f.

```
void UseCastTypes()
{
    float f = (float)1.0d;
    Debug.Log(f);
} // 1
```

Of course, this can be avoided if we start off with the correct type to assign by using 1.0f to indicate that we're using 1.0d as a float and not a double. Although many conversions are automatic between int and float, for example, not all conversions can be done for you.

When faced with making different data structures for different needs, you'll end up with more and more new data types. This leads to more and more mismatching of data. New data types diminish your object's ability to inherit from other objects; therefore, we lose the power of an object oriented programming language.

All forms of data we create are based on the Object class, and as such we're able to use Object as a common ground to cast them from. However, we run into problems when casting incorrectly or not knowing what to cast a value to. This is the problem with type-safe programming languages; using an object is an unfortunate work-around to which we should have a better method, to ensure that we don't run into mismatching data.

There is a way to make your data more flexible, and to do this we need generic types.