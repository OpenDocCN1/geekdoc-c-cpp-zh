```
79     // Returns the value of the string
80     const char * const get(void) const
81     {
82         return (data);
83     }
84 };
85 /**********************************************************************
86  * operator + -- Combine two  v_strings                                *
87  ************************************************************************/
88 v_string operator + (
89     const v_string &first,    // First string
90     const v_string &second    // Second string
91 )
92 {
93     char tmp[100];        // Combined string
94
95     strcpy(tmp, first.get());
96     strcat(tmp, second.get());
97
98     // Strings put together
99     v_string together(tmp);
100    return (together);
101 }
102
103 /**********************************************************************
104  * combine -- Combine two strings and                                  *
105  *     print the result.                                               *
106  ************************************************************************/
107 static void combine(
108     const v_string &first,  // First string
109     const v_string &second  // Second string
110 )
111 {
112     v_string together; // Strings put together
113     together = first + second;
114
115     std::cout << "Combination " <<
116         together.get() << '\n';
117 }
118
119 int main()
120 {
121     // Strings to combine
122     v_string first("First:");
123     v_string second("Second:");
124     combine(first, second);
125     return (0);
126 }
```