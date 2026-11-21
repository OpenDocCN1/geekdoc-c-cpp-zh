question node has an Answer value of null, it is the last question in the series. In other words, the answer the computer will guess is stored either in the node pointed to by the current question's YesNode reference or in its NoNode reference.

When the player answers the "legs" question, the value of current is updated. If the player's answer to the "legs" question is yes, the current node becomes the YesNode associated with the "legs" question. If the player's answer is no, the current node becomes the NoNode associated with the "legs" question. Figure 19-23 shows the loop that contains this decision. While the current node is a question node, questions continue to be displayed. The loop ends when an answer node is encountered. For example, in the first round of the game, after the "legs" question, an answer node ("dog" or "fish") is encountered immediately.

```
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