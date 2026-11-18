```
88  * push_three -- Push three items onto a stack    *
89  *                                                *
90  * Exceptions:                                    *
91  *   If i3 is less than zero, a "problem"           *
92  *   class exception is thrown.                     *
93  ****************************************************/
94  static void push_three(
95      const int i1,      // First value to push
96      const int i2,      // Second value to push
97      const int i3       // Third value to push
98  )
99  {
100     // Stack on which to push things
101     stack a_stack;
102
103     a_stack.push(i1);
104     a_stack.push(i2);
105     a_stack.push(i3);
106
107     if (i3 < 0)
108         throw (problem("Bad data"));
109 }
110
111 int main(void)
112 {
113     try {
114         push_three(1, 3, -5);
115     } catch (problem &info) {
116
117         std::cout << "Exception caught: " <<
118             info.what << std::endl;
119
120         exit(8);
121     } catch (...) {
122
123         std::cout <<
124             "Caught strange exception " <<
125             std::endl;
126
127         exit(9);
128     }
129     std::cout << "Normal exit" << std::endl;
130     return (0);
131 }
```