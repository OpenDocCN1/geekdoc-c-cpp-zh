```
// test class Tree
static void Main()
{
    Tree tree = new Tree();

    Console.WriteLine("Inserting values: ");
    Random random = new Random();

    // insert 10 random integers from 0-99 in tree
    for (var i = 1; i <= 10; i++)
    {
        int insertValue = random.Next(100);
        Console.Write($"{insertValue} ");
        tree.InsertNode(insertValue);
    }

    // perform preorder traversal of tree
    Console.WriteLine("\n\nPreorder traversal");
    tree.PreorderTraversal();

    // perform inorder traversal of tree
    Console.WriteLine("\n\nInorder traversal");
    tree.InorderTraversal();

    // perform postorder traversal of tree
    Console.WriteLine("\n\nPostorder traversal");
    tree.PostorderTraversal();
    Console.WriteLine();
}
}
```

```
Inserting values:
39 69 94 47 50 72 55 41 97 73

Preorder traversal
39 69 47 41 50 55 94 72 73 97

Inorder traversal
39 41 47 50 55 69 72 73 94 97

Postorder traversal
41 55 50 47 73 72 94 69 39
```

# Fig. 19.21 | Testing class Tree with a binary tree. (Part 2 of 2)

Class TreeNode (lines 8–54 of Fig. 19.20) is a self-referential class containing three properties—LeftNode and RightNode of type TreeNode and Data of type int. TreeNode is not a public class, because only class List needs to manipulate TreeNodes. Initially, every TreeNode is a leaf—by default LeftNode and RightNode are initialized to null. We discuss Tree method Insert (lines 27–53) shortly.

Class Tree (lines 57–141) manipulates objects of class TreeNode. Class Tree has as private data root (line 59)—a reference to the root node of the tree—which is null by