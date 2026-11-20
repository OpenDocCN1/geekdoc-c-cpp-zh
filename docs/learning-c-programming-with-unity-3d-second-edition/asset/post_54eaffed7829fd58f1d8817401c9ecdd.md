
Using an <int, object> key value pair isn't very different from using a regular array. Dictionaries use generics to help make any combination of types to map from one type to another, not just referencing objects by a number. These can be used for any number of data systems. Usually, when addressing a number of similar associations, we can use dictionaries to a great degree.

With this sort of data structure, we're allowed to ask how many zombies there are in the scene, with int numZombies = MyDictionary["zombies"]; Using a dictionary in this way adds a simple interface for storing an arbitrary number of values and things in the scene.

### 7.19.2 ContainsKey

To put a Dictionary to some use, we'll count how many GameObjects have the same name in the scene.

```
Dictionary<string, int> objectIntPair = new Dictionary<string, int>();
GameObject[] allObjects = FindObjectsOfType<GameObject>();
for (int i = 0; i < allObjects.Length; i++)
{
    // get the name of the object
    string name = allObjects[i].name;

    // check if we have a key with matching name
    if (objectIntPair.ContainsKey(name))
    {
        // found another, add 1
        objectIntPair[name]++;
    }
    else
    {
        // found at least 1
        objectIntPair.Add(name, 1);
    }
}
```

A dictionary called objectIntPair stores a string for the name of an object and an int to count how many objects have that name. Then we get an array of all the GameObjects in the scene called allObjects.

A foreach loop iterates through each object in the allObjects array. A check is made with ContainsKey() on the objectIntPair. The ContainsKey() function checks the dictionary if the string passed to it has already been added to the dictionary.

The if-else statement uses objectIntPair.Add(name, 1); to both add a new key to the dictionary and increment the value for that key to 1. If the name is already in the dictionary, the value stored there is incremented.

![](img/c2d973d966e3bd0374c67db0671bafd0_585_0.png)

The scene reveals that there are 5 cubes in the scene and one Main Camera, one Directional Light and one DictionariesStacksAndQueues object.

### 7.19.3 Stacks

A stack is basically an array with some added features. You get a Push(), a Pop(), and a Peek() function when you do use a stack. The names of the functions might not mean a lot, but they can act as a clue as to what they do.

A stack is basically an array which you can mentally imagine as an actual stack of books. The top of the stack is where all of the functions perform their operations. Pushing an object onto the stack loads another book on the top of the stack. Peeking at it means to look at the contents of the book on the top of the stack. Popping the stack means to take the top item on the stack off, not that popping a book makes all that much sense.

### 7.19.3.1 A Basic Example

A stack is an array with a specific order. To maintain the order of the stack you're only able to use three commands to access the contents of the stack. The first function is Push() which adds a new object to the top of the stack. To see what's on the top of the stack you use Peek(). To take the top object from the stack you use Pop().

```
Stack stack = new Stack();
stack.Push("First"); /* "First" */
stack.Push("Second"); /* ["First"] */
stack.Push("Third"); /*
    "Second"[1]
    "First"[0]
    "Third"[2]
*/
object peeked = stack.Peek();/*
    "Third"[2]
*/
Debug.Log(peeked);
// Third
```

Push() makes the size of the stack longer. Objects down in the stack are not accessible using Peek() or Pop(). This enforces the fact that the Stack is meant to be accessed in a specific manner. This behavior is called "Last in first out" ordering. Peek() will return the value of the object on the top of the stack, but will not remove it.

```
object popped = stack.Pop();
/*
     [Diagram: Stack visualization with "Third", "Second", "First"]
*/
Debug.Log(popped); // Third
// Second
object secondPeek = stack.Peek();
Debug.Log(secondPeek); // Second
```

To get the value of the object at the top of the stack and remove it use Pop(). By popping the stack you shorten the stack and the item before the top is promoted.

### 7.19.4 Movement Stack

Movement systems are often best managed by abstracting how something moves from asking it to move. This is best illustrated with the following:

```
public enum Moves
{
    None,
    Left,
    Right,
    Forward,
    Backward
}
```

You should limit your tasks to basic parameters. Let complex behavior do its work on its own. With a short set of Moves in the enum above we could move an object around with a short set of commands using a stack.

```csharp
public void Move()
{
    if (Movements.Count > 0)
    {
        StartCoroutine(Movements.Pop());
    }
}
```

```csharp
private IEnumerator MoveTo(Vector3 direction)
{
    Vector3 start = transform.position;
    Vector3 finish = transform.position + direction;
    float t = 0;
    while (t < 1)
    {
        transform.position = Vector3.Lerp(start, finish, t);
        t += Time.deltaTime;
        yield return new WaitForEndOfFrame();
    }
    Move();
}
```

A MonoBehaviour called MoveStack has the above two statements. The public function Move() simply looks at a stack of IEnumerators called Movements and Starts the co-routine at the top of the stack. The Movement stack has a property called Count which is greater than 0 so long as there's something to Pop from the top of the stack. The MoveTo co-routine it starts is the same sort of co-routine we saw in the previous chapter. At the end of the co-routine we call on Move again to check if there's another object in the stack to execute.

```csharp
private Stack<IEnumerator> Movements;

public void AddMove(Moves move)
{
    if (Movements == null)
        Movements = new Stack<IEnumerator>();

    switch (move)
    {
        case Moves.None:
            Movements.Push(MoveTo(Vector3.zero));
            break;
        case Moves.Left:
            Movements.Push(MoveTo(Vector3.left));
            break;
        case Moves.Right:
            Movements.Push(MoveTo(Vector3.right));
            break;
        case Moves.Forward:
            Movements.Push(MoveTo(Vector3.forward));
            break;
        case Moves.Backward:
            Movements.Push(MoveTo(Vector3.back));
            break;
    }
}
```

To add movements to the MonoBehaviour MoveStack, we have the AddMove() function which accepts the Moves enum. The switch statement pushes the IEnumerator MoveTo() with different Vector3 values based on the incoming Moves enum into the Movements stack.

```
GameObject capsule = GameObject.CreatePrimitive(PrimitiveType.Capsule);
MoveStack mover = capsule.AddComponent<MoveStack>();
mover.AddMove(Moves.None);
mover.AddMove(Moves.Forward);
mover.AddMove(Moves.None);
mover.AddMove(Moves.None);
mover.AddMove(Moves.Right);
mover.AddMove(Moves.None);
mover.AddMove(Moves.Right);
mover.Move();
```

This simplifies moving around a game object. Simply AddMove() and then tell the script to Move(). In the scene a capsule appears and begins moving around based on the stack of Movement commands.

Stacks aren’t as intuitive since the ordering is “last in first out.” The last command you add to the stack is the first command to be executed. An undo list is often a stack, since you want to keep the most recent command at the top of the stack. To have a better sense of execution order a Queue is more often used.

### 7.19.5 Queues

A Queue is first in first out. So by adding objects at the start of the queue, they’re the first to come back out of a queue. So in the code fragment below we add first second and third in that order to the queue.

```
Queue queue = new Queue();
queue.Enqueue("First");
queue.Enqueue("Second");
queue.Enqueue("Third");
Debug.Log(queue.Peek());
// First
Debug.Log(queue.Dequeue());
// First
Debug.Log(queue.Dequeue());
// Second
Debug.Log(queue.Dequeue());
// Third
```

When we dequeue we get first second and third in the same order we added them. Rather than Push() and Pop() to add and remove from a stack we use Enqueue() and Dequeue() to add and remove from the Queue type. The Peek() function remains the same between the Stack and Queue types.

A modification to the MoveStack MonoBehaviour to a MoveQueue MonoBehaviour swaps the Stack for a Queue. Likewise, the commands in the AddMove() function change from Push() to Enqueue().
