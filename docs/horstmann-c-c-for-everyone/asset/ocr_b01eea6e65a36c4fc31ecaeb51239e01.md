```
30
31 BinarySearchTree::BinarySearchTree()
32 {
33 root = NULL;
34 }
35
36 void BinarySearchTree::print() const
37 {
38 if (root != NULL)
39 {
40 root->print_nodes();
41 }
42 }
43
44 void BinarySearchTree::insert(string data)
45 {
46 TreeNode* new_node = new TreeNode;
47 new_node->data = data;
48 new_node->left = NULL;
49 new_node->right = NULL;
50 if (root == NULL)
51 {
52 root = new_node;
53 }
54 else
55 {
56 root->insert_node(new_node);
57 }
58 }
59
60 void TreeNode::insert_node(TreeNode* new_node)
61 {
62 if (new_node->data < data)
63 {
64 if (left == NULL)
65 {
66 left = new_node;
67 }
68 else
69 left->insert_node(new_node);
70 }
71 else if (data < new_node->data)
72 {
73 if (right == NULL)
74 {
75 right = new_node;
76 }
77 else
78 right->insert_node(new_node);
79 }
80 }
81
82
83
84
85 int BinarySearchTree::count(string data) const
86 {
87 if (root == NULL) { return 0; }
88
```