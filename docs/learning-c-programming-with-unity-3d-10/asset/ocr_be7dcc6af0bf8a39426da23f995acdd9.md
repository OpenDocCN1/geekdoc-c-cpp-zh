We're accessing all of the array, not just a single item in it, so we don't need to use something like foreach(GameObject g in boxes[0]) which would infer that at index 0 of boxes, there's an array for us to iterate through. Though arrays of arrays are possible, it's not our goal here. Iterating through arrays with the foreach doesn't give us the benefit of a counter like in the for loop, so we need to do the same thing as if we were using a while loop or a heavily rearranged for loop by setting up a counter ahead of time.

```
//Update is called once per frame
void Update ()
{
    int i = 0;
    foreach (GameObject go in boxes)
    {
        go.transform.position = new Vector3(1.0f, 0, 0);
        i++;
        print(i);
    }
}
```

Let's check our Console panel in the editor to make sure that this is working. It looks like the loop is repeating like one would expect. At the beginning of the Update () function, int i is set to 0; then while the foreach loop is iterating, it's incrementing the value up by 1 until each item in boxes has been iterated through.

![](bbox=[0.24, 0.45, 0.76, 0.74])

Put the i to some use within the foreach loop statement by multiplying the x of the vector by i * 1.0f to move each cube to a different x location. Note that multiplying any number against 1 is all that interesting, but this is just a simple part of this demonstration. Again, check in the editor to make sure that each cube is getting put in a different x location by running the game.

```
//Update is called once per frame
void Update ()
{
    int i = 0;
    foreach (GameObject go in boxes)
    {
        go.transform.position = new Vector3(i * 1.0f, 0, 0);
```