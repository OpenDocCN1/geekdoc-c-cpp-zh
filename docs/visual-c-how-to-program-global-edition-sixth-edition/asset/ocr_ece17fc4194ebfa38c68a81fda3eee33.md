```
19 // display a welcome message to the GradeBook user
20 public void DisplayMessage()
21 {
22 // auto-implemented property CourseName gets the name of course
23 Console.WriteLine(
24 $"Welcome to the grade book for\n{CourseName}\n");
25 }
26
27 // perform various operations on the data
28 public void ProcessGrades()
29 {
30 // output grades array
31 OutputGrades();
32
33 // call method GetAverage to calculate the average grade
34 Console.WriteLine($"\nClass average is {GetAverage():F}");
35
36 // call methods GetMinimum and GetMaximum
37 Console.WriteLine($"Lowest grade is {GetMinimum()}");
38 Console.WriteLine($"Highest grade is {GetMaximum()}\n");
39
40 // call OutputBarChart to display grade distribution chart
41 OutputBarChart();
42 }
43
44 // find minimum grade
45 public int GetMinimum()
46 {
47 var lowGrade = grades[0]; // assume grades[0] is smallest
48
49 // loop through grades array
50 foreach (var grade in grades)
51 {
52 // if grade lower than lowGrade, assign it to lowGrade
53 if (grade < lowGrade)
54 {
55 lowGrade = grade; // new lowest grade
56 }
57 }
58
59 return lowGrade; // return lowest grade
60 }
61
62 // find maximum grade
63 public int GetMaximum()
64 {
65 var highGrade = grades[0]; // assume grades[0] is largest
66
67 // loop through grades array
68 foreach (var grade in grades)
69 {
70 {
```