![](bbox=[0.03, 0.1, 0.69, 0.33])

Figure 19-19 Typical execution of the DoesItHaveLegs program

As you can see in Figure 19-19, when the computer cannot guess the animal, it “gives up” and asks you to name the new animal. The computer also learns to differentiate between the animal it guesses and your secret choice by having you supply an appropriate yes-or-no question. When the computer guesses “dog” but your secret animal is “horse,” you might enter an appropriate distinguishing question such as, “Do people ride it?” By teaching the computer one difference between “dog” and “horse,” the computer knows more during the next game. For example, the next time you indicate that your secret animal has legs, the computer can ask an additional differentiating question such as “Do people ride it?” The computer can also make a more refined guess based on your answer—“Is it a horse?” or “Is it a dog?”

To use the DoesItHaveLegs program, you can define a Node class, as coded on the left side of Figure 19-20 and diagramed on the right side. Each Node has a Question, an Answer, and two references: the YesNode and the NoNode. The reference links are used to point to the next two question-and-answer pairs—one or the other will be displayed depending on whether the answer to the current question is yes or no.

```
```
class Node
{
    public Node YesNode {get; set;}
    public string Question {get; set;}
    public string Answer {get; set;}
    public Node NoNode {get; set;}
}
```
```

| Question |
| Answer |
| YesNode | NoNode |

Figure 19-20 The Node class

As the game progresses and new Node objects are inserted into a binary tree, each Node is one of two types:

> "" A question node is one that contains a question but no answer. This type of node is never the final node in a branch. When this type of node is encountered, more questions should be asked. For example, the node that contains the “legs” question is a question node.

> >>> Node
> In the Node class in Figure 19-20, the fields were not defined as auto-implemented properties because they are not used in the class's methods. As you learned in Chapter 7, auto-implemented properties like those shown in Figure 19-20, you do not explicitly declare the corresponding implied fields.