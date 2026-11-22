```
string className = arrayListA[i].GetType().Name;
switch (className)
{
    case "Road":
        ((Road)arrayListA[i]).WhichClass();
        ((Road)arrayListA[i]).PrintRoadType();
        ((Road)arrayListA[i]).TollPayRequest();
        Console.WriteLine("");
        break;
    case "TollRoad":
        ((TollRoad)arrayListA[i]).WhichClass();
        ((TollRoad)arrayListA[i]).PrintRoadType();
        ((TollRoad)arrayListA[i]).TollPayRequest();
        Console.WriteLine("");
        break;
    case "Highway":
        ((Highway)arrayListA[i]).WhichClass();
        ((Highway)arrayListA[i]).PrintRoadType();
        ((Highway)arrayListA[i]).TollPayRequest();
        Console.WriteLine("");
        break;
    case "SuperHighway":
        ((SuperHighway)arrayListA[i]).WhichClass();
        ((SuperHighway)arrayListA[i]).PrintRoadType();
        ((SuperHighway)arrayListA[i]).TollPayRequest();
        Console.WriteLine("");
        break;
}
Console.ReadKey();
```

Notes: The correct results are observed: each object type is properly identified using GetType.Name().

94. Reimplement the above solution using the is operator rather than GetType.Name() to test for the class. Write three solutions, as follows:

+   * one using List<Road>
+   * one using List<object>
+   * one using an ArrayList

```
Solution using a List<Road>
using System;
using System.Collections;
using System.Collections.Generic;

static void Main(string[] args)
{
    Road road1 = new Road();
    TollRoad road2 = new TollRoad();
    Highway road3 = new Highway();
    SuperHighway road4 = new SuperHighway();

    List<Road> roadlistA = new List<Road>();
    roadlistA.Add(road1); roadlistA.Add(road2);
    roadlistA.Add(road3); roadlistA.Add(road4);

    for (int i = 0; i < roadlistA.Count; i++)
    {
        if (roadlistA[i] is TollRoad)
        {
            ((TollRoad)roadlistA[i]).WhichClass();
            ((TollRoad)roadlistA[i]).PrintRoadType();
            ((TollRoad)roadlistA[i]).TollPayRequest();
        }
    }
```

```
Solution using an ArrayList
using System;
using System.Collections;
using System.Collections.Generic;

static void Main(string[] args)
{
    Road road1 = new Road();
    TollRoad road2 = new TollRoad();
    Highway road3 = new Highway();
    SuperHighway road4 = new SuperHighway();

    ArrayList arrayListA = new ArrayList();
    arrayListA.Add(road1); arrayListA.Add(road2);
    arrayListA.Add(road3); arrayListA.Add(road4);

    for (int i = 0; i < arrayListA.Count; i++)
    {
        if (arrayListA[i] is TollRoad)
        {
            ((TollRoad)arrayListA[i]).WhichClass();
            ((TollRoad)arrayListA[i]).PrintRoadType();
            ((TollRoad)arrayListA[i]).TollPayRequest();
        }
    }
```