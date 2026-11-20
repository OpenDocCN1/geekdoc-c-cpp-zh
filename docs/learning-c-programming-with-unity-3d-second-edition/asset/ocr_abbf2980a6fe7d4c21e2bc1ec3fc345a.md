This code will produce a simple white line that starts at the origin and points up in the y-axis unit. Rays are useful tools that show an object’s direction or angle of movement. We’ll take a closer look once we get more used to how Gizmos are used. Assuming the object with the script applied is a cube at the origin of the scene, you’ll have a similar effect to the following figure:

![](bbox=[0.335, 0.172, 0.65, 0.422])

# 6.15.4 Using Gizmos

```
Gizmos.DrawLine(transform.position, Vector3.zero);
```

The Gizmos DrawLine() from transform.position to Vector3.zero traces a line from the object’s center to the scene origin. The appearance of the Gizmos class cannot function outside of the OnDrawGizmos() function. Using the Gizmos class in an Update() function will not produce any results.

![](bbox=[0.285, 0.59, 0.7, 0.94])