```
66     cout << "Error indexing parents vector." << endl;
67     exit(1);
68   }
69   return parents[k];
70 }
71
72 // *********************************************************************
73 // Returns a pointer to a specified child
74 // *********************************************************************
75 Person *Person::getChild(int k)
76 {
77   if (k < 0 || k >= children.size())
78   {
79     cout << "Error indexing children's vector." << endl;
80     exit(1);
81   }
82   return children[k];
83 }
84
85 // *************************************************************
86 // overloaded stream output operator
87 // *************************************************************
88 ostream & operator<<(ostream & out, Person p)
89 {
90   out << "operator name = " << p.name << " >> " << endl;
91   if (p.mom != NULL)
92     out << "mom = " << p.mom->name << endl;
93   for (int k = 0; k < p.parents.size(); k++)
```