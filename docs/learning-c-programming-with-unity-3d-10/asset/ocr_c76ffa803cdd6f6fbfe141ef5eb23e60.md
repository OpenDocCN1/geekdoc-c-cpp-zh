For games such as tower defense, or anything where a character needs to shoot at the closest target and then move on to the next closest, we can use sorting to help provide the character with some more interesting behaviors. Perhaps he can target more than one object with different weapons at the same time. Maybe the character can simply shoot at the closest three objects. The great thing about writing your own game is that you can explore behaviors like this freely, but only once you understand how to use the code you’re writing. There are many different ways to accomplish the same task, and you’re not limited to the out parameter. We could have done the following instead:

```
GameObject[] sortObjects(GameObject[] objects)
{
    for(int i = 0; i < objects.Length-1; i++)
    {
        Vector3 PositionA = objects[i].transform.position;
        Vector3 PositionB = objects[i+1].transform.position;
        Vector3 VectorToA = PositionA - transform.position;
        Vector3 VectorToB = PositionB - transform.position;
        float DistanceToA = VectorToA.magnitude;
        float DistanceToB = VectorToB.magnitude;
        if(DistanceToA > DistanceToB)
        {
            GameObject temp = objects[i];
            objects[i] = objects[i+1];
            objects[i+1] = temp;
        }
    }
    return objects;
}
```

Here we simply return the objects and make sure that we use GameObject[] sortObjects(GameObject[] objects); however, this isn’t fun. We wouldn’t have been able to see the out keyword in action using an interesting behavior. We’re not limited by how our functions operate with C#. We’re able to use its flexibility to test out various ideas, not only with game play but with the language itself. Of course in the end, we’re required to keep our code as simple as possible. The out keyword is best used when we can’t return a single value. In the case with a single return value, the later version of sortObjects where we simply return the sorted array is more readable.

One last thing before moving on is to remember that sorting is usually quite expensive. In this example, we don’t notice how long this is taking since there aren’t many objects to sort through. Try the example again with several hundred objects in the scene.

![](bbox=[0.102, 0.661, 0.898, 0.941])