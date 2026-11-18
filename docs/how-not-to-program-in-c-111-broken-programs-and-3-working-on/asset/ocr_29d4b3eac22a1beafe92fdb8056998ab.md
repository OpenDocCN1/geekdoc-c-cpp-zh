```
76 );
77 public:
78 tree(void) { root = NULL; }
79 // Destructor defaults
80
81 private:
82 // No copy constructor
83 tree(const tree &);
84
85 // No assignment operator
86 tree & operator = (const tree &);
87
88 public:
89 // Add a new data to our tree
90 void enter(
91 // Data to add
92 const char *const data
93 ) {
94 enter_one(root, data);
95 }
96
97 // Find all words that start
98 // with the given prefix
99 void find(
100 const char start[] // Starting string
101 )
102 {
103 find_one(start, root, true);
104 }
105 };
106 /**********************************************************************/
107 * tree::enter_one -- enter a data into
108 * the tree
109 ***********************************************************************/
110 void tree::enter_one(
111 node *&new_node, // Sub-tree to look at
112 const char *const data // Word to add
113 )
114 {
115 int result; // result of strcmp
116
117 // see if we have reached the end
118 if (new_node == NULL) {
119 new_node = new node;
120
121 new_node->left = NULL;
122 new_node->right = NULL;
123 new_node->data = strdup(data);
```