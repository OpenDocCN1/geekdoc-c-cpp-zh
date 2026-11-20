```
GameObject yObj = (GameObject)y;
Vector3 tPos = Target.transform.position;
Vector3 xPos = xObj.transform.position;
Vector3 yPos = yObj.transform.position;
float xDistance = (tPos - xPos).magnitude;
float yDistance = (tPos - yPos).magnitude;
if (xDistance > yDistance)
{
    return 1;
} else if (xDistance < yDistance)
{
    return -1;
} else
{
    return 0;
}
}
}
```

The above code has added Target GameObject and some math to check the distance from object x to the Target and the distance to object y. Once these two values are found, we compare them. If the distance to the first object is greater, then we return 1; if the value is less, we return -1. If neither of these two cases is fulfilled, then we return 0, inferring that x and y are equal.

The ArrayList.Sort() function uses the different -1, 1, and 0 values to move the objects it's comparing. 1 means to move the x object up one in the array, -1 down one in the array, and finally 0 means don't move any objects. Under the hood, the Sort() uses what is often referred to as a quicksort algorithm.

# 7.9.5 Using IComparer

In the Example component, we'll add the following code to the Update () loop:

```
public GameObject[] SortedByDistance;
void Update ()
{
    ArrayList ObjectList = new ArrayList ();
    GameObject[] Objects = GameObject.FindObjectsOfType (typeof
(GameObject)) as GameObject[];
    foreach (GameObject go in Objects)
    {
        ObjectList.Add (go);
    }
    DistanceComparer dComparer = new DistanceComparer ();
    dComparer.Target = this.gameObject;
    ObjectList.Sort (dComparer);
    SortedByDistance = new GameObject[ObjectList.Count];
    ObjectList.CopyTo (SortedByDistance);
}
```

In the above code, we create a new instance of the DistanceComparer object. The gameObject which has the Example.cs component attached is then assigned to the Target object. This provides the interface with a reference to compare objects in the ArrayList to.

Once the Target is assigned, we can use the ObjectList.Sort() with the dComparer in the argument list. This tells the sort to do its work with your new IComparer algorithm. This then returns another array that is sorted by distance.