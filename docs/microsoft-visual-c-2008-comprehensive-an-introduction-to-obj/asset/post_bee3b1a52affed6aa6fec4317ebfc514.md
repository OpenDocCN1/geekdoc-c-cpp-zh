
question node has an Answer value of null, it is the last question in the series. In other words, the answer the computer will guess is stored either in the node pointed to by the current question's YesNode reference or in its NoNode reference.

When the player answers the "legs" question, the value of current is updated. If the player's answer to the "legs" question is yes, the current node becomes the YesNode associated with the "legs" question. If the player's answer is no, the current node becomes the NoNode associated with the "legs" question. Figure 19-23 shows the loop that contains this decision. While the current node is a question node, questions continue to be displayed. The loop ends when an answer node is encountered. For example, in the first round of the game, after the "legs" question, an answer node ("dog" or "fish") is encountered immediately.

```csharp
current = root;
while(current.Answer == null)
{
    Console.Write("{0} >> ", current.Question);
    answer = Console.ReadLine();
    if(answer == "y")
        current = current.YesNode;
    else
        current = current.NoNode;
}
Console.Write("Is it a {0}? >> ", current.Answer);
answer = Console.ReadLine();
if(answer == "y")
    Console.Write("Yay! I win. It's a {0}. ", current.Answer);
else
    // Code that executes when computer's animal guess is incorrect
    // It prompts for a differentiating question
    // and assigns values to the current object's YesNode
    // and NoNode pointers
```

Figure 19-23 Decision that updates current node

When an answer node is encountered, the loop in Figure 19-23 ends and the computer displays a question in the form "Is it a __?", using the type of animal stored in the current object's Answer node. For example, when the player responds "y" to the "legs" question, the computer asks, "Is it a dog?"

If the player indicates that the computer has guessed the correct animal (by entering "y"), the game ends, and the user can choose to play again. However, if the computer has guessed the wrong animal, the computer prompts the player for a question that differentiates the user's animal from the current object's Answer.

For example, when the computer asks "Is it a dog?", but the player's secret animal was "horse," the computer prompts the player to enter a question that differentiates a horse from a dog. The question might be "Can you ride it?" or "Does it eat hay?" or "Does it most often live in a stable?"

Suppose the player indicates that the differentiating question should be “Can you ride it?” The results look like Figure 19-24. The current Node (the top shaded Node in the figure) held the Answer “dog” (which caused the “Is it a dog?” question), so “dog” becomes the Answer in a new Node, and the current object’s NoNode is set to point to the new Node. The player’s secret animal, “horse,” is placed in the Answer of another new Node, and that Node’s reference is assigned to the current object’s YesNode. (Each of these new Nodes has no Question value assigned; they are answer nodes.) The current Node is no longer an answer node; it is no longer a final leaf on a branch of the tree.

![](img/eb7f478c8faf5839c481ed4df6f56c8b_895_0.png)

Figure 19-24 The tree after the user enters a differentiating question for horse and dog

Instead, it becomes a question node. Its Question becomes the horse-dog differentiating question (“Do people ride it?”), and its Answer becomes null. Figure 19-25 shows the code that carries out the construction and assignment of the newNodes.

```csharp
Node newYesNode = new Node();
Node newNoNode = new Node();
Console.Write("I give up. What was your animal? >> ");
usersAnimal = Console.ReadLine();
Console.WriteLine("Enter a question for which the answer to");
Console.WriteLine(" \"Is it a {0}?\" is yes", usersAnimal);
Console.Write(" and the answer to \"Is it a {0}?\" is no >> ",
current.Answer);
usersQuestion = Console.ReadLine();
newNoNode.Answer = current.Answer;
current.NoNode = newNoNode;
current.Question = usersQuestion;
current.Answer = null;
current.YesNode = newYesNode;
newYesNode.Answer = usersAnimal;
```

Figure 19-25 Assigning values to the tree's nodes after the computer makes an incorrect guess

## CHAPTER NINETEEN

If the player wants to continue the game, the process starts over. The player thinks of an animal, such as "gerbil." The current Node is set to restart the game using the first question "Does the animal you are thinking of have legs?" When the player answers "y", current is set to its own YesNode reference, and the player will be asked "Do people ride it?" When the player answers "n", current is set to its own NoNode reference, and the player is asked "Is it a dog?" When the player responds "n", the player is asked to provide the secret animal and a question that differentiates a gerbil and a dog. Figure 19-26 shows an extended game.

```csharp
using System;

class DoesItHaveLegs
{
    public static void Main()
    {
        Node root = new Node();
        root.Question = "Does the animal you are thinking of have legs? >> ";
        Node firstNo = new Node();
        firstNo.Answer = "fish";
        Node firstYes = new Node();
        firstYes.Answer = "dog";
        root.NoNode = firstNo;
        root.YesNode = firstYes;
        Node current;
        bool wantsToPlay = true;
        string answer;
        string usersAnimal;
        string usersQuestion;
        while (wantsToPlay)
        {
            current = root;
            while (current.Answer == null)
            {
                Console.Write("{0} >> ", current.Question);
                answer = Console.ReadLine();
                if (answer=="y")
                    current = current.YesNode;
                else
                    current = current.NoNode;
            }
            Console.Write("Is it a {0}? >> ", current.Answer);
            answer = Console.ReadLine();
            if (answer == "y")
                Console.Write("Yay! I win. It's a {0}. ", current.Answer);
            else
            {
                Node newYesNode = new Node();
                Node newNoNode = new Node();
                Console.Write("I give up. What was your animal? >> ");
                usersAnimal = Console.ReadLine();
                Console.WriteLine("Enter a question for which the answer to");
                Console.WriteLine(" \"Is it a {0}?\" is yes", usersAnimal);
                Console.Write(" and the answer to \"Is it a {0}?\" is no >> ",
                current.Answer);
                usersQuestion = Console.ReadLine();
                newNoNode.Answer = current.Answer;
                current.NoNode = newNoNode;
                current.Question = usersQuestion;
                current.Answer = null;
                current.YesNode = newYesNode;
                newYesNode.Answer = usersAnimal;
            }
            Console.Write("Do you want to play again? >> ");
            answer = Console.ReadLine();
            if(answer == "y")
                wantsToPlay = false;
        }
    }
}
```

Figure 19-26 The DoesItHaveLegs program (continued)

Figure 19-26 (continued)

![](img/eb7f478c8faf5839c481ed4df6f56c8b_897_0.png)

Figure 19-27 Long game session of DoesItHaveLegs

The tree stored within the `DoesItHaveLegs` program can continue to grow until no more computer memory is left for new nodes. With each animal that the computer fails to guess, it learns a new differentiating question to add to the logical tree. You could write a game program similar to “Does it have legs?” without using a self-referential class in a binary tree, but understanding these topics makes the logic much simpler to comprehend.

- T T F

### TWO TRUTHS AND A LIE: USING TREES

- 1. Linked lists, stacks, and queues are nonlinear data structures.
- 2. In a tree, each node contains multiple self-referential links that branch to diverse paths.
- 3. Each link in a node of a binary tree refers to a left child and a right child.

*The false statement is #1. A tree is a nonlinear data structure, but linked lists, stacks, and queues are linear data structures.*

## YOU DO IT

## CREATING A SIMULATION USING A QUEUE

In a bank, customers waiting in line for a teller operate as a queue; that is, the first person in line is the first one to leave the line after being served. In the next steps, you will create a simulation for a bank. The bank officials want to know how long customers must wait in line before a teller serves them.

### To create an application that simulates a waiting line:

- 1. Open a new file in your text editor and type the first few lines of a class that will simulate waiting time in a queue.

```csharp
using System;
using System.Collections;
public class WaitingTime
{
    public static void Main()
    {
        Queue aQueue = new Queue();
  
```

- 2. The simulation requires some assumptions. Assume that you want the simulation to run for 10 minutes of a teller’s open-window time. Assume that a random number of customers from none to four might join the waiting line in any minute, and that it takes a teller one minute to serve a customer. Also assume that after the simulation period finishes, the line waiting for the teller will be closed, but any customers already in line will be served. Declare some constants and variables for these factors. The variable customerBeingServed will hold the minute during which a customer enters the line; this variable can be subtracted from the current minute when the customer is served to calculate timeWaited.
