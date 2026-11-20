```
89 return highGrade; // return highest grade
90 } // end method getMaximum
91
92 // determine average grade for particular set of grades
93 public double getAverage( int[] setOfGrades )
94 {
95 int total = 0; // initialize total
96
97 // sum grades for one student
98 for ( int grade : setOfGrades )
99 total += grade;
100
101 // return average of grades
102 return (double) total / setOfGrades.length;
103 } // end method getAverage
104
105 // output bar chart displaying overall grade distribution
106 public void outputBarChart()
107 {
108 System.out.printIn( "Overall grade distribution:" );
109
110 // stores frequency of grades in each range of 10 grades
111 int[] frequency = new int[ 11 ];
112
113 // for each grade in GradeBook, increment the appropriate frequency
114 for ( int studentGrades : grades )
115 {
116 for ( int grade : studentGrades )
117 ++frequency[ grade / 10 ];
118 } // end outer for
119
120 // for each grade frequency, print bar in chart
121 for ( int count = 0; count < frequency.length; count++ )
122 {
123 // output bar label ("00-09: ", ..., "90-99: ", "100: ")
124 if ( count == 10 )
125 System.out.printf( "%5d: ", 100 );
126 else
127 System.out.printf( "%02d-%02d: ",
128 count * 10, count * 10 + 9 );
129
130 // print bar of asterisks
131 for ( int stars = 0; stars < frequency[ count ]; stars++ )
132 System.out.print( "*" );
133 System.out.printIn(); // start a new line of output
134 } // end outer for
135 } // end method outputBarChart
136
137 // output the contents of the grades array
138 public void outputGrades()
139 {
```

Fig. 7.18 | GradeBook class using a two-dimensional array to store grades. (Part 3 of 4.)