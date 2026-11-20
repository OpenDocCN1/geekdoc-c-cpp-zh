
Using more than one out parameter allows you to create multiple values.

```
/* this works with multiple values */
int i, j, k;
/* */
/* */
/* GetThreeValuesOut(out i, out j, out k);
/* */
/* */
/* */
/* Debug.Log("i: " + i + " j: " + j + " k: " + k);*/
```

The above code produces the following in the Console:

![](img/c2d973d966e3bd0374c67db0671bafd0_420_0.png)

Using the function in this way allows you to produce many useful operations on incoming values as well. The additional benefit is the fact that the function can act as a pure function. This means that as long as none of the variables inside of the function rely on anything at the class level, the code can be copied and pasted or moved to any other class quite easily.

```
void GoingInAndOut(int inValue, out int outValue)
{
/* */
outValue = inValue * 2;
/* */
}/* outValue is set to inValue multiplied by 2 */
```

The outValue can be based on incoming parameters.

```
int i = 0;
/* */
GoingInAndOut(6, out i);
/* */
Debug.Log(i);/* comes out as 12 */
```

This example shows an incoming parameter that is multiplied by 2 before it's assigned to the outValue parameter. The out keyword is handy and allows for more tidy functions. A simple function in Unity is called the Physics.Raycast(): function.

```
Ray ray = new Ray(transform.position, transform.forward);
RaycastHit raycastHit;
/* */
if(Physics.Raycast(
/* */
/* conditional statement */
/* if there's anything */
/* actually hit by the ray */
AimPoint.transform.position = raycastHit.point;
Quaternion normal = Quaternion.LookRotation(raycastHit.normal, AimPoint.transform.up);
AimPoint.transform.rotation = normal;
}
```

The function returns a bool, true if the raycast hits something, and false if it doesn't. In the scene, the OutParameters object is aimed at a lower area of a sphere.

![](img/c2d973d966e3bd0374c67db0671bafd0_421_0.png)

When we play the scene the AimPoint object jumps to the point on the sphere where the ray intersects with a physics object.

Compare the out parameter with how a tuple works. The readability doesn't indicate what values are contained in var abc. The values are masked, and you'd need to have the function close by to read what's hidden in the abc variable before it's assigned.

```csharp
(int a, int b, int c) GetThreeValuesOut()
{
    return (a: 1, b: 2, c: 3);
}
/*
    var abc = GetThreeValuesOut();
    Debug.Log("a: " + abc.a + " b: " + abc.b + " c: " + abc.c);
*/
```

This shouldn't diminish the usability of a tuple by any means, it's just something to keep in mind when choosing between out parameters or a tuple return value. The tuple requires unboxing from a var, out is explicit.

## 6.18.2 Simple Sort (Bubble Sort)

In the scene are plenty more Spheres to deal with. Lists of monsters and values make for an important part of any list of data when making decisions on what to do in an environment.

![](img/c2d973d966e3bd0374c67db0671bafd0_422_0.png)

Around our OutParameter object we have several other game objects duplicated from the sphere where we cast a ray. We're going to create a simple ArrayList that will have all the objects in the scene added to it. Then we're going to create a new GameObject[] array that will be sorted based on the distance to the capsule.

Sorting algorithms have a long history in computer programming. Many thesis papers have been written on the topic. However, we're going to make use of a simple sort algorithm to order an array of game objects from the shortest distance to the longest distance.

We'll start with a simple system to get an ArrayList of objects in the scene.

```
GameObject[] allObjects = FindObjectsOfType<GameObject>();
ArrayList sphereList = new ArrayList();
foreach(GameObject go in allObjects)
{
    bool isSphere = go.name.Contains("Sphere");
    if(isSphere)
    {
        sphereList.Add(go);
    }
}
```

The allObjects GameObject[] array gathers all of the GameObjects in the scene. Then an ArrayList called sphereList is created to store any object with "sphere" in its name.

After the sphereList is populated, a new GameObject[] array is created to store the unsorted sphereList.

```
/* now we have some objects to sort*/
GameObject[] spheres = new GameObject[sphereList.Count];
/* copy the list to the array */
sphereList.CopyTo(spheres);
```

Now we're ready to sort through the sphereList based on distance by plugging in the target gameObject, the unsorted array and the sorted array into the SortDistanceFromObject function.

```
bool SortDistanceFromObject(GameObject target, GameObject[] unsorted, out GameObject[] sorted)
{
    int len = unsorted.Length;
    for (int i = 0; i < len; i++)
    {
        /* start at the beginning of the array */
        for (int j = 0; j < len - i - 1; j++)
        {
            /* then compare everyone against every other one */
            /* get positions of an object in the array */
            /* and the following one. */
            Vector3 posA = unsorted[j].transform.position;
            Vector3 posB = unsorted[j + 1].transform.position;

            /* get the distance from the target */
            float distA = (posA - target.transform.position).magnitude;
            float distB = (posB - target.transform.position).magnitude;

            /* compare distances */
            if (distA > distB)
            {
                /* if B is further than A then swap them */
                GameObject temp = unsorted[j];
                unsorted[j] = unsorted[j + 1];
                unsorted[j + 1] = temp;
            }
        }
    }
    sorted = unsorted;
    return sorted.Length > 0;
}
```

The first outer loop for(int i = 0; i < len; i++) starts with the first object in the unsorted list. The inner loop for(int j = 0; j < len - i - 1; j++) iterates through the rest of the array.

To clarify, assume we might have an array with 4 items. The outer loop starts with item 1, then the inner loop compares the first item against the second. The second to the third, and the third item to the fourth. The outer loop counts up 1, then the inner loop compares first to second, and second to third. Then the last iteration compares the first and second again. Each time swapping the lower value toward the first value in the array.

The unsorted array is now sorted so we can assign the array to the out parameter's sorted GameObject[] array.

```
sorted = unsorted;
return sorted.Length > 0;
```

## 6.18.3 Simple Sort Proof

To test our sort, we'll use a for loop. Each higher value in the array will hold onto a different model. The furthest model will be the last in the array and thus have the highest index in array. The closest object will be at GameObjectArray[0], and the furthest one will be at the end of the array. Therefore, if there are 10 objects in the scene, the furthest object will be at GameObjectArray[9]. Remember that arrays start at 0, not 1.

```
/* now send the unsorted array to the function, then get a sorted array out */
if(SortDistanceFromObject(gameObject, spheres, out spheres))
{
    int lineHeight = 1;
    foreach(GameObject go in spheres)
    {
        Vector3 up = new Vector3(){ y = lineHeight++ * 0.5f};
        Debug.DrawRay(go.transform.position, up, Color.red);
    }
}
```

To help visualize how the objects are arranged in the array we'll draw a longer line based on the position the object is in the array. The first item will have a short red line, and the last item will have the longest line drawn up from the game object.

![](img/c2d973d966e3bd0374c67db0671bafd0_424_0.png)

As you move the OutParameter game object around in the scene, you'll notice the length of the lines changing based on the distance away from the capsule. This means that you can use this sort algorithm to place a priority on which object is closest and which is the furthest away based on its index in the array.

## 6.18.4 What We've Learned

We should leave off here for now; sorting is a very deep topic that leads into the very messy guts of computer science. The algorithm isn't complete and lacks any efficiency. It's effective, but only superficially. The only reason why this works at all is the fact that Update() is called many times per second.

Bubble sorting is slow. For just the handful of items we have in the scene, its performance will not hinder your computer's frame rate. However with many more objects the performance will get worse. Most of the commonly used sorting algorithms have names such as bubble sort, heap sort, or quick sort. This means we looked at the first two elements in the array, and if one had some greater value than the other, we swap them.

For games such as tower defense, or anything where a character needs to shoot at the closest target and then move on to the next closest, we can use sorting to help provide the character with some more interesting behaviors. Perhaps he can target more than one object with different weapons at the same time. Maybe the character can simply shoot at the closest three objects. The great thing about writing your own game is that you can explore behaviors like this freely, but only once you understand how to use the code you're writing.

In the end, we're required to keep our code as simple as possible. The out keyword is best used when we can't return a single value. In the case with a single return value, the later version of sortObjects where we simply return the sorted array is more readable.
