# DISPLAY 7.14 Two-Dimensional Array (part 2 of 3)

```
41 compute_st_ave(grade, st_ave);
42 compute_quiz_ave(grade, quiz_ave);
43 display(grade, st_ave, quiz_ave);
44 return 0;
45 }
46 void compute_st_ave(const int grade[][NUMBER_QUIZZES], double st_ave[])
47 {
48 for (int st_num = 1; st_num <= NUMBER_STUDENTS; st_num++)
49 { //Process one st_num:
50 double sum = 0;
51 for (int quiz_num = 1; quiz_num <= NUMBER_QUIZZES; quiz_num++)
52 sum = sum + grade[st_num - 1][quiz_num - 1];
53 //sum contains the sum of the quiz scores for student number st_num.
54 st_ave[st_num - 1] = sum/NUMBER_QUIZZES;
55 //Average for student st_num is the value of st_ave[st_num-1]
56 }
57 }
58
59 void compute_quiz_ave(const int grade[][NUMBER_QUIZZES], double quiz_ave[])
60 {
61 for (int quiz_num = 1; quiz_num <= NUMBER_QUIZZES; quiz_num++)
62 { //Process one quiz (for all students):
63 double sum = 0;
64 for (int st_num = 1; st_num <= NUMBER_STUDENTS; st_num++)
65 sum = sum + grade[st_num - 1][quiz_num - 1];
66 //sum contains the sum of all students' scores on quiz number quiz_num.
67 quiz_ave[quiz_num - 1] = sum/NUMBER_STUDENTS;
68 //Average for quiz quiz_num is the value of quiz_ave[quiz_num - 1]
69 }
70 }
71
72
73 //Uses iostream and iomanip:
74 void display(const int grade[][NUMBER_QUIZZES],
75 const double st_ave[], const double quiz_ave[])
76 {
77 using namespace std;
78 cout.setf(ios::fixed);
79 cout.setf(ios::showpoint);
80 cout.precision(1);
81 cout << setw(10) << "Student"
82 << setw(5) << "Ave"
83 << setw(15) << "Quizzes\n";
84 for (int st_num = 1; st_num <= NUMBER_STUDENTS; st_num++)
85 //(Display for one st_num:
(continued)
```