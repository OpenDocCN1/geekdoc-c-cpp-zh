That will be 10 tokens please!

This shows clearly how the virtual method TollPayRequest in the parent class is overridden in each of the child classes. And even for the class two levels down, SuperHighway, we see that it has also overridden the method that was originally declared virtual at its highest ancestor class.

91. Predict what the output of the code below is. Note and explain the difference in output between this program and the output from the preceding exercise.

```
using System;
using System.Collections.Generic;
using System.Collections.Generic;
namespace PracticeYourCsharp
{
	<The classes Road etc. go here>

	class Program
	{
		static void Main(string[] args)
		{
			Road road1 = new Road();
			TollRoad road2 = new TollRoad();
			Highway road3 = new Highway();
			SuperHighway road4 = new SuperHighway();

			List<Road> roadlistA = new List<Road>();
			// Now add each of the objects to the list.
			roadlistA.Add(road1);
			roadlistA.Add(road2);
			roadlistA.Add(road3);
			roadlistA.Add(road4);

			foreach (Road x in roadlistA)
			{
				x.TollPayRequest();
				x.PrintRoadType();
				x.WhichClass();
				Console.WriteLine("");
			}
		}
	}
}
```

Output
That will be 1 token please!
I am a Road!
My class using GetType = Road

That will be 3 tokens please!
I am a Road!
My class using GetType = TollRoad

That will be 5 tokens please!
I am a Road!
My class using GetType = Highway

That will be 10 tokens please!
I am a Road!
My class using GetType = SuperHighway

Differences
Each one of them is printing out the statement I am a Road! That is, each object is running the method PrintRoadType() from the class Road instead of the method PrintRoadType() for their own class.
(Note that this excercise is similar to excercises 83 and 84.)

# Explanation