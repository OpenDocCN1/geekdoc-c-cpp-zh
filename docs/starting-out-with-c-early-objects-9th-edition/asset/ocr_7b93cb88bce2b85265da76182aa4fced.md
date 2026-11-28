# Program 19-5 (continued)

```
73 //***************************************************************
74 // Return a pointer to a specified child *
75 //***************************************************************
76 Person *Person::getChild(int k) const
77 {
78 if (k < 0 || k >= children.size())
79 {
80 cout << "Error indexing children's vector." << endl;
81 exit(1);
82 }
83 return children[k];
84 }
85
86 //***************************************************************
87 // Overloaded stream output operator *
88 //***************************************************************
89 ostream & operator<<(ostream & out, Person p)
90 {
91 out << "<person name = " << p.name << ">" << '\n';
92 if (p.parents.size() > 0)
93 out << " <parents>" << '<' << ';';
94 for (int k = 0; k < p.parents.size(); k++)
95 {
96 out << " " << p.parents[k]->name << ' ' << ';';
97 }
98 if (p.parents.size() > 0)
99 out << " </parents>" << '\n';
100 if (p.children.size() > 0)
101 out << " <children>" << '<' << ';';
102 for (int k = 0; k < p.children.size(); k++)
103 {
104 out << " " << p.children[k]->name << ' ' << ';';
105 }
106 if (p.children.size() > 0)
107 out << " </children>" << '\n';
108 out << "</person>" << '\n';
109 return out;
110 }
111
112 int main(int argc, char** argv)
113 {
114 // Here are the people
115 Person adam("Adam", male);
116 Person eve("Eve", female);
117 Person joan("Joan", female);
118
119 // Adam and Eve are parents of Abel
```