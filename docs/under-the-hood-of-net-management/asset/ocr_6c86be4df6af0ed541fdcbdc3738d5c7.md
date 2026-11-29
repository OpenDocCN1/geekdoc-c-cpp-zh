```
string panda = "bear";
panda = String.Concat(panda, "cat");
```

Listing 4.26: The compiler explicitly calling the String.Concat method.

As you can see, the compiler is doing its best to help out the developer, but this is not without pitfalls. For example, perhaps the most pervasive challenge with string concatenation involves building a large string composed of many known elements. Approaching this problem with simple concatenation techniques leads to the creation of many small objects that must be garbage collected, potentially incurring unnecessary cost (see Listing 4.27).

```
public static string SerializeGeometry(IEnumerable<GeographicPoint> points)
{
    string result = "<Coordinates>";
    
    foreach (var point in points)
    {
        result += "\t<Coordinate>" + point + "</Coordinate>";
    }
    
    result += "</Coordinate>";
    return result;
}
```

Listing 4.27: String concatenation in a loop.

The SerializeGeometry method creates an XML string based on an IEnumerable of GeographicPoint. There are an unknown number of elements in the sequence, as it is iterated, appending many strings as needed to the resulting variable. Since string is immutable, this causes a new string to be allocated at every pass through the loop. This problem can be prevented by using the StringBuilder class.