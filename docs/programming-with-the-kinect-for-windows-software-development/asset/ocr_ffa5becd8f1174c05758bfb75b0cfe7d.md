```
paths = (List<RecordedPath>)formatter.Deserialize(kbStream);
}

public List<RecordedPath> Paths
{
    get { return paths; }
}

public bool Match(List<Vector2> entries,
    float threshold, float minimalScore, float minSize)
{
    return Paths.Any(path => path.Match(entries, threshold, minimalScore, minSize));
}

public void Persist(Stream kbStream)
{
    BinaryFormatter formatter = new BinaryFormatter();
    formatter.Serialize(kbStream, Paths);
}

public void AddPath(RecordedPath path)
{
    path.CloseAndPrepare();
    Paths.Add(path);
}
}
}
```

As you can see, the learning machine also provides a way to serialize and deserialize its content using a BinaryFormatter.

The next step is to fill the learning machine you've created with many templates or patterns representing many different gestures!

For an accurate match, you will have to provide the learning machine you have created with as many templates as you can.

# Detecting a gesture

Using your brand-new learning machine, you can start writing the code required to create the TemplatedGestureDetector class.

This class inherits from GestureDetector class (in the same way AlgorithmicGestureDetector does in Chapter 6):

```
using System.Linq;
using System.IO;
using Microsoft.Kinect;

namespace Kinect.Toolbox
{
}
```