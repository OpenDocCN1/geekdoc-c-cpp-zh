```
}
```

```
public void setSpeed(float newSpeed)
{
	speed = newSpeed;
}
```

```
public float getSpeed()
{
	return (speed)
}
```

```
}
```

```
public void Start ()
{
	Bike myBike = new Bike();
	myBike.setSpeed (23.0f);
	print (myBike.getSpeed());
}
}
```

In the previous code, you may notice at least two differences compared to the previous code that we have created:

At the start of the code, the following two lines of code have been added:

```
using UnityEngine;
using System.Collections;
```

The keyword using is called a directive; in this particular case it is used to import what is called a put simply, by adding this directive you are effectively importing (or gaining access to) a collection of classes or data types. Each of these namespaces or “libraries” includes useful classes for