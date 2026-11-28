```
16	return;
17	}
18
19	// If num is already in tree: return
20	if (tree->value == num)
21		return;
22
23	// The tree is not empty: insert the new node into the
24	// left or right subtree
25	if (num < tree->value)
26		insert(tree->left, num);
27	else
28		insert(tree->right, num);
29	}
30
31	//********************************************************
32	// destroySubTree is called by the destructor. It *
33	// deletes all nodes in the tree. *
34	//********************************************************
35	void IntBinaryTree::destroySubTree(TreeNode *tree)
36	{
37		if (!tree) return;
38		destroySubtree(tree->left);
39		destroySubtree(tree->right);
40		// Delete the node at the root
41		delete tree;
42	}
43
44	//********************************************************
45	// searchNode determines if a value is present in *
46	// the tree. If so, the function returns true. *
47	// Otherwise, it returns false. *
48	//********************************************************
49	bool IntBinaryTree::search(int num) const
50	{
51		TreeNode *tree = root;
52
53		while (tree)
54		{
55			if (tree->value == num)
56				return true;
57			else if (num < tree->value)
58				tree = tree->left;
59			else
60				tree = tree->right;
61		}
62		return false;
63	}
64
65	//********************************************************
66	// remove deletes the node in the given tree *
67	// that has a value member the same as num. *
68	//********************************************************
```