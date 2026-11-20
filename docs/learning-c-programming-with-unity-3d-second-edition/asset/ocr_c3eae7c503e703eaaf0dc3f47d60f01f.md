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

# 7.19.5 Queues

A Queue is first in first out. So by adding objects at the start of the queue, they’re the first go come back out of a queue. So in the code fragment below we add first second and third in that order to the queue.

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