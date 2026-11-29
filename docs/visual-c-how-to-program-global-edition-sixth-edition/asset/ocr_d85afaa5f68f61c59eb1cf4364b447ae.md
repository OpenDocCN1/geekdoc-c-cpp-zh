```
50        RightNode.Insert(insertValue);
51        }
52    }
53 }
54 }
55 // class Tree declaration
56
57 public class Tree
58 {
59     private TreeNode root;
60
61     // Insert a new node in the binary search tree.
62     // If the root node is null, create the root node here.
63     // Otherwise, call the insert method of class TreeNode.
64     public void Insert(int insertValue)
65     {
66         if (root == null)
67         {
68             root = new TreeNode(insertValue);
69         }
70         else
71         {
72             root.Insert(insertValue);
73         }
74     }
75
76     // begin preorder traversal
77     public void PreorderTraversal()
78     {
79         PreorderHelper(root);
80     }
81
82     // recursive method to perform preorder traversal
83     private void PreorderHelper(TreeNode node)
84     {
85         if (node != null)
86         {
87             // output node Data
88             Console.Write("{0} ", node.Data);
89
90             // traverse left subtree
91             PreorderHelper(node.LeftNode);
92
93             // traverse right subtree
94             PreorderHelper(node.RightNode);
95         }
96     }
97
98     // begin inorder traversal
99     public void InorderTraversal()
100     {
101         InorderHelper(root);
102     }
```