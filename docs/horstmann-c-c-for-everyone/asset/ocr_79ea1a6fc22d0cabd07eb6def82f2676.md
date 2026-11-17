```
89     else if (root->find(data)) { return 1; }
90     else { return 0; }
91     }
92     
93     void BinarySearchTree::erase(string data)
94     {
95     // Find node to be removed
96     TreeNode* to_be_removed = root;
97     TreeNode* parent = NULL;
98     bool found = false;
99     while ((!found && to_be_removed != NULL)
100     {
101     if (to_be_removed->data < data)
102     {
103     parent = to_be_removed;
104     to_be_removed = to_be_removed->right;
105     }
106     else if (data < to_be_removed->data)
107     {
108     parent = to_be_removed;
109     to_be_removed = to_be_removed->left;
110     }
111     else found = true;
112     }
113     if (!found) return;
114     
115     // to_be_removed contains data
116     
117     // If one of the children is empty, use the other
118     
119     if (to_be_removed->left == NULL || to_be_removed->right == NULL)
120     {
121     TreeNode* new_child;
122     if (to_be_removed->left == NULL)
123     {
124     new_child = to_be_removed->right;
125     }
126     else
127     {
128     new_child = to_be_removed->left;
129     }
130     if (parent == NULL) // Found in root
131     {
132     root = new_child;
133     }
134     else if (parent->left == to_be_removed)
135     {
136     parent->left = new_child;
137     }
138     else
139     {
140     parent->right = new_child;
141     }
142     return;
143     }
144     
145     // Neither subtree is empty
146     
147     
148    
```