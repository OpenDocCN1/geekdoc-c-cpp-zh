```
75             preOrderHelper( ptr->rightPtr ); // traverse right subtree
76         } // end if
77     } // end function preOrderHelper
78
79     // utility function to perform inorder traversal of Tree
80     void inOrderHelper( TreeNode< NODETYPE > *ptr ) const
81     {
82         if ( ptr != 0 )
83         {
84             inOrderHelper( ptr->leftPtr ); // traverse left subtree
85             cout << ptr->data << ' '; // process node
86             inOrderHelper( ptr->rightPtr ); // traverse right subtree
87         } // end if
88     } // end function inOrderHelper
89
90     // utility function to perform postorder traversal of Tree
91     void postOrderHelper( TreeNode< NODETYPE > *ptr ) const
92     {
93         if ( ptr != 0 )
94         {
95             postOrderHelper( ptr->leftPtr ); // traverse left subtree
96             postOrderHelper( ptr->rightPtr ); // traverse right subtree
97             cout << ptr->data << ' '; // process node
98         } // end if
99     } // end function postOrderHelper
100 }; // end class Tree
101 #endif
```

Fig. 19.22 | Tree class-template definition. (Part 3 of 3)

# Tree Member Function insertNodeHelper

The Tree class's utility function insertNodeHelper (lines 46–66) is called by insertNode (lines 18–21) to recursively insert a node into the tree. A node can only be inserted as a leaf node in a binary search tree. If the tree is empty, a new TreeNode is created, initialized and inserted in the tree (lines 50–51).

If the tree is not empty, the program compares the value to be inserted with the data value in the root node. If the insert value is smaller (line 55), the program recursively calls insertNodeHelper (line 56) to insert the value in the left subtree. If the insert value is larger (line 60), the program recursively calls insertNodeHelper (line 61) to insert the value in the right subtree. If the value to be inserted is identical to the data value in the root node, the program prints the message " dup" (line 63) and returns without inserting the duplicate value into the tree. Note that insertNode passes the address of rootPtr to insertNodeHelper (line 20) so it can modify the value stored in rootPtr (i.e., the address of the root node). To receive a pointer to rootPtr (which is also a pointer), insertNodeHelper's first argument is declared as a pointer to a pointer to a TreeNode.

# Tree Traversal Functions

Member functions preOrderTraversal (lines 24–27), inOrderTraversal (lines 30–33) and postOrderTraversal (lines 36–39) traverse the tree and print the node values. For the purpose of the following discussion, we use the binary search tree in Fig. 19.23.