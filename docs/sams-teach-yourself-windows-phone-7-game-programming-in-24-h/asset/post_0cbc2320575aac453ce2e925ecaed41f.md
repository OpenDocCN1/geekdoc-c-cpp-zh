
## LISTING 11.3 Entire Grouping Demo Program (Continued)

```
void RemoveCleaner()
{
    if (cleaners.Count > 0)
    cleaners.RemoveAt(0);
}

void AddCleaner()
{
    Sprite obj = new Sprite(Content, spriteBatch);
    obj.image = circleImage;
    obj.position = new Vector2((float)rand.Next(0, 760),
    (float)rand.Next(0, 450));
    cleaners.Add(obj);
}

void AddTrash()
{
    Sprite obj = new Sprite(Content, spriteBatch);
    obj.image = trashImage;
    obj.position = new Vector2((float)rand.Next(0, 760),
    (float)rand.Next(0, 450));
    trash.Add(obj);
}

int FindNearestTrash(Vector2 pos)
{
    int target = -1;
    float closest = 9999;

    if (trash.Count == 0) return -1;

    for (int n = 0; n < trash.Count; n++)
    {
    float dist = Distance(pos, trash[n].position);
    if (dist < closest)
    {
    closest = dist;
    target = n;
    }
    }

    return target;
}

void CollectTrash(Vector2 pos)
{
    if (trash.Count == 0) return;

    for (int n = 0; n < trash.Count; n++)
    {
    float dist = Distance(pos, trash[n].position);
    if (dist < 8)
    {
    score++;
    trash.RemoveAt(n);
    break;
    }
    }
}

float Distance(Vector2 A, Vector2 B)
{
    double diffX = A.X - B.X;
    double diffY = A.Y - B.Y;
    double dist = Math.Sqrt(Math.Pow(diffX, 2) + Math.Pow(diffY, 2));
    return (float)dist;
}

float TargetAngle(Vector2 p1, Vector2 p2)
{
    return TargetAngle(p1.X, p1.Y, p2.X, p2.Y);
}

float TargetAngle(double x1, double y1, double x2, double y2)
{
    double deltaX = (x2 - x1);
    double deltaY = (y2 - y1);
    return (float)Math.Atan2(deltaY, deltaX);
}

Vector2 Velocity(float angle, float acceleration)
{
    double x = Math.Cos(angle) * acceleration;
    double y = Math.Sin(angle) * acceleration;
    return new Vector2((float)x, (float)y);
}
}
```

## Simulating Group Dynamics

The key to this simulation example is a pair of linked lists called cleaners and trash. A linked list is a managed collection for a single type of data, like our Sprite class. In C#, the list is defined with the data type (Sprite) as a template in brackets: List<Sprite> cleaners;

The list is created in LoadContent():
cleaners = new List<Sprite>();

At this point, the list is ready to be filled with Sprite objects. Each object is a separate, complete Sprite object with its own properties and methods. A new object is added to the list with the Add() method. This code creates a new Sprite object and adds it to the list:

```
Sprite sprite = new Sprite(Content, spriteBatch);
sprite.position = new Vector2(0, 0);
cleaners.Add(sprite);
```

> Testing revealed that the simulation locks up when there are more than about 250 robots, at which point it is difficult to click the minus button to reduce the population.

## Using List Objects

You can add as many objects to the list as you want, using a for loop, or by reading data in from a level file, or by any other means, and the list will grow as needed to contain all the objects being added. When objects have been added to the list, they can be forgotten to a certain degree. It's up to us to make sure we can identify each object inside the list later if we want to use a specific object. For instance, if all the objects for a game are stored in a list like this, and you want to highlight the player's character, then there must be a way to uniquely identify that sprite among all the others. This can be done by adding an identifier to the Sprite class, such as an ID number or name string. We aren't doing that in this simulation because every object has equal treatment.

There will be at least two different points where all the objects in the list must be accessed—from Update() and Draw(). That is, again, the very least number of times, while you might need to access the list elsewhere to test for collisions or for other purposes. There are two ways to iterate the list, using a for loop or using a foreach iterator.

A property of List provides the number of items it contains, called Count. For example:

```
for (int n = 0; n < cleaners.Count; n++)
{
    //reference cleaners[n]
}
```

Another way to access a list is with a foreach loop such as this:

```
foreach (Sprite sprite in cleaners)
{
    //reference sprite
}
```

## Creating and Using a List

A List is like an array, but it is much easier to use. Let's learn how to create a List container for other objects.

- 1. Define the new List variable in the program's global variables section. In the brackets, you will define the type of data that the List will contain— which can be anything, such as Sprite or int or string.

  ```
  List<string> groceries;
  ```

- 2. Create or initialize the List variable, again with the data type in brackets.
  - Plus, don't forget the parentheses at the end! The parentheses mean this is a function—or rather, method—call, the constructor method to be precise.

  ```
  groceries = new List<string>();
  ```

- 3. Add items to the list like so:

  ```
  groceries.Add("butter");
  groceries.Add("milk");
  groceries.Add("bread");
  ```

- 4. Access the items in the list using either a for loop with the groceries.Count property, or a foreach loop with the groceries object.

  ```
  foreach (string item in groceries)
  {
      // ... do something with the item here
  }
  ```

## Iteration Techniques Compared

There are distinct advantages to both iteration mechanisms, depending on programming needs. The numeric for loop is helpful when you want to find the index position of a certain object in the list and then reference it later with indexers ([]). For instance, you might keep track of a “clicked” object with a number variable, and then just index inside the list with that variable, like so: `cleaners[clicked].Move();`

The foreach loop is easier to use if you just want to do a quick update of every object, and is commonly used to update the position or draw the object. Of course, there are many other purposes for a foreach iteration, and this is just one example.

In the simulation project, all the robot cleaners are drawn with just two lines of code:

```
foreach (Sprite spr in cleaners)
spr.Draw();
```

> Very complex-appearing A.I. behaviors can seem to derive from surprisingly simple algorithms. When it comes down to analysis, simple rules determine human behavior in social environments too!

But in another part of the project, an index for loop is used to find the nearest trash. This snippet of code from the FindNearestTrash() method looks for the closest trash item by calculating the distance to every item in the trash list, keeping track of the index of the closest one with an int variable called closest. That specific trash item can then be found by indexing into trash with the variable.

```
for (int n = 0; n < trash.Count; n++)
{
    float dist = Distance(pos, trash[n].position);
    if (dist < closest)
    {
        closest = dist;
        target = n;
    }
}
```

That's all there is to it! In the final analysis, we use the distance calculation for many, many things in an ordinary video game!

## Summary

This hour was primarily concerned with creating a group of sprites in order to update and draw them as a group. While studying that basic premise for the hour, we developed an interesting simulation with ramifications for game A.I. that can be studied and improved on. The basic code presented in this hour is found at the core of most game engines in one form or another.

## Q&A

- **Q.** Would it be possible to cause the “robots” in the game to collide with each other rather than just moving over the top of each other?
- **A.** Yes, that can be done, but it adds a strain to the program due to the way in which many robots will head toward a single trash item. An interesting modification might be to cause the robots to go after only the trash that is not already being targeted.

- **Q.** Can the simple white circles and red boxes be replaced with better artwork?
- **A.** Yes indeed. Just look at the circle.png and trash.png files and replace them with your own. But I recommend keeping the size of each image at 32×32 pixels.
