writing files to disk for saving lengthy game info or perhaps loading information from a web server, we will require functions that reach beyond the built-in tools that Unity 3D starts us off with.

It should also be mentioned that the free version of Unity 3D will allow you to use only the System and Unity 3D DLLs. The pro version will allow you to use many external libraries for various purposes. With a pro license, you'll be able to use open source libraries for playing with the Microsoft Kinect, or Nintendo Nunchuk.

In addition, it's also possible to write your own DLLs creating libraries for your game. This might allow you to add in platform-specific functions to accelerate various aspects of the game outside of the abilities of the built-in Unity 3D tools or engine.

# 4.6 Functions

Functions, sometimes called methods, contain statements which can process data. The statements can or cannot process data. Methods can be accessed by other statements. This action is referred to as calling a function or making a function call. In this chapter we touch on the Start (), but we've yet to figure out why the Start () functions work.

So far we've created a class and we gave the class some places to store data. We've even used some of those variables in Unity 3D. We saw how to add a C# class to our game objects in a scene. In Chapter 3, it was a cube in a scene. Then we exposed some more variables to the editor. This coding, however, hardly makes for a very interesting video game. To add any sort of behavior, we'll need to add in logic. Logic can't be determined without a function to run the logic. The logic needs to process data for anything in the game to happen.

To coordinate this merging of data and logic, we'll need to write some functions.

# 4.6.1 What Are Functions?

In Chapter 3, we talked about the process of shampooing. A second look at the idea of a function is to comprehend the words wash, rinse, and repeat in more depth. If you've never heard of the word wash before then you're probably dirty, or a computer. Computers need every word defined for them before they understand it.

```
void Wash ()
{

void Rinse ()
{

void Repeat ()
{
}
```

On a superficial level, we've used the above code to define the three words used to shampoo hair. However, none of the definitions contains any actions. They define the words or identifiers, but when they're used nothing will happen. However, the computer will be able to Wash (); Rinse (); Repeat (); without any problems now.

In the MyClass we wrote:

```
public void PrintNum ()
{
    Debug.Log (anotherNum);
}
```

which is quite a simple function.