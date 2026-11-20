```
int k;
goingOut(out i, out j, out k);
print(i + " " + j + " " + k);
}
```

The above code produces 1, 2, 3 in the Console. Using the function in this way allows you to produce many useful operations on incoming values as well. The additional benefit is the fact that the function can act as a pure function. This means that as long as none of the variables inside of the function rely on anything at the class level, the code can be copied and pasted or moved to any other class quite easily.

```
void inAndOut(int inComing, out int outGoing)
{
    outGoing = inComing * 2;
}
void Start ()
{
    int outValue = 0;
    print(outValue); //writes 0 to the console
    inAndOut(6, out outValue);
    print(outValue); //writes 12 to the console
}
```

This example shows an inComing value that is multiplied by 2 before it's assigned to the outGoing value. The variable outValue is initialized before the function is used and then it's assigned a new value when the function is executed. The out keyword is handy and allows for more tidy functions.

# 6.18.2 Simple Sort (Bubble Sort)

Arrays are an integral part of any game. Lists of monsters and values make for an important part of any list of data when making decisions on what to do in an game. We'll start with a simple scene.

![](bbox=[0.13, 0.55, 0.86, 0.8])

To the Capsule in the scene, attach a new script component named OutParameter; we'll add our new behavior using the out parameter here. We're going to create a simple ArrayList that will have all of the objects in the scene added to it. Then we're going to create a new GameObject[] array that will be sorted based on the distance to the capsule.

Sorting algorithms have a long history in computer programming. Many thesis papers have been written on the topic. However, we're going to make use of a simple sort algorithm to order an array of game objects from the shortest distance to the longest distance.