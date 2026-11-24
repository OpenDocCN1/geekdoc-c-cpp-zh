![](bbox=[0.12, 0.04, 0.31, 0.14])

# FIGURE 7-6 Center the gesture to the origin.

To be able to accomplish these operations successfully, you first must develop a method to normalize a gesture (defined by a list of Vector2) to a specific number of points.

Now let's work through all the steps required to complete the working code.

First, you need to know the length of a gesture (the sum of the distance between consecutive points). To do so, use the following extension method (more information about extension methods can be found at http://msdn.microsoft.com/en-us/library/bb383977.aspx):

```
// Get Length of path
using System;
using System.Collections.Generic;
using System.Linq;
using System.Ling;
public static Float Length(this List<Vector2> points)
{
    float length = 0;

    for (int i = 1; i < points.Count; i++)
    {
        length += (points[i - 1] - points[i]).Length;
    }

    return length;
}
```

So the code to normalize a gesture is as follows:

```
using System;
using System.Collections.Generic;
using System.Linq;
static List<Vector2> ProjectListToDefinedCount(List<Vector2> positions, int n)
{
    List<Vector2> source = new List<Vector2>(positions);
    List<Vector2> destination = new List<Vector2>
    {
        source[0]
    };

    // define the average length of each segment
    float averageLength = positions.Length() / (n - 1);
    float currentDistance = 0;

    for (int index = 1; index < source.Count; index++)
    {
        Vector2 pt1 = source[index - 1];
```