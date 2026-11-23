
## DISPLAY 7.13 Two-Dimensional Array (part 2 of 3)

```
41 compute_st_ave(grade, st_ave);
42 compute_quiz_ave(grade, quiz_ave);
43 display(grade, st_ave, quiz_ave);
44 return 0;
45 }

46 void compute_st_ave(const int grade[][NUMBER_QUIZZES], double st_ave[])
47 {
48 for (int st_num = 1; st_num <= NUMBER_STUDENTS; st_num++)
49 {//Process one st_num:
50 double sum = 0;
51 for (int quiz_num = 1; quiz_num <= NUMBER_QUIZZES; quiz_num++)
52 sum = sum + grade[st_num - 1][quiz_num - 1];
53 //sum contains the sum of the quiz scores for student number st_num.
54 st_ave[st_num - 1] = sum/NUMBER_QUIZZES;
55 //Average for student st_num is the value of st_ave[st_num-1]
56 }

57 

58 
59 void compute_quiz_ave(const int grade[][NUMBER_QUIZZES], double quiz_ave[])
60 {
61 for (int quiz_num = 1; quiz_num <= NUMBER_QUIZZES; quiz_num++)
62 {//Process one quiz (for all students):
63 double sum = 0;
64 for (int st_num = 1; st_num <= NUMBER_STUDENTS; st_num++)
65 sum = sum + grade[st_num - 1][quiz_num - 1];
66 //sum contains the sum of all student scores on quiz number quiz_num.
67 quiz_ave[quiz_num - 1] = sum/NUMBER_STUDENTS;
68 //Average for quiz quiz_num is the value of quiz_ave[quiz_num - 1]
69 }

70 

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
85 {//Display for one st_num:
```

## DISPLAY 7.13 Two-Dimensional Array (part 3 of 3)

```
cout << setw(10) << st_num
<< setw(5) << st_ave[st_num - 1] << " ";
for (int quiz_num = 1; quiz_num <= NUMBER_QUIZZES; quiz_num++)
cout << setw(5) << grade[st_num - 1][quiz_num - 1];
cout << endl;
}
cout << "Quiz averages = ";
for (int quiz_num = 1; quiz_num <= NUMBER_QUIZZES; quiz_num++)
cout << setw(5) << quiz_ave[quiz_num - 1];
cout << endl;
}
```

## Sample Dialogue

> <The dialogue for filling the array grade is not shown.>

| Student | Ave | Quizzes |
|---|---|---|
| 1 | 10.0 | 10 10 10 |
| 2 | 1.0 | 2 0 1 |
| 3 | 7.7 | 8 6 9 |
| 4 | 7.3 | 8 4 10 |
| Quiz averages = | 7.0 | 5.0 7.5 |

## DISPLAY 7.14 The Two-Dimensional Array grade

![](img/298fcbdcc3d8829b3c53e1cb0b8e9bd9_452_0.png)

## DISPLAY 7.15 The Two-Dimensional Array grade (Another View)

![](img/298fcbdcc3d8829b3c53e1cb0b8e9bd9_453_0.png)

score for quiz 2, and so forth. Display 7.15 illustrates the relationship between the arrays grade, st_ave, and quiz_ave. In that display, we have shown some sample data for the array grade. This data, in turn, determines the values that the program stores in st_ave and in quiz_ave. Display 7.15 also shows these values, which the program computes for st_ave and quiz_ave.

The complete program for filling the array grade and then computing and displaying both the student averages and the quiz averages is shown in Display 7.13. In that program we have declared array dimensions as global named constants. Since the procedures are particular to this program and could not be reused elsewhere, we have used these globally defined constants in the procedure bodies, rather than having parameters for the size of the array dimensions. Since it is routine, the display does not show the code that fills the array.

## PITFALL Using Commas Between Array Indexes

Note that in Display 7.13 we wrote an indexed variable for the two-dimensional array grade as grade[student_num - 1][quiz_num - 1] with two pairs of square brackets. In some other programming languages it would be written with one pair of brackets and commas as follows: grade[st_num - 1, quiz_num - 1]; this is incorrect in C++. If you use grade[st_num - 1, quiz_num - 1] in C++ you are unlikely to get any error message, but it is incorrect usage and will cause your program to misbehave.

## SELF-TEST EXERCISES

20. What is the output produced by the following code?

```
int my_array[4][4], index1, index2;
for (index1 = 0; index1 < 4; index1++)
    for (index2 = 0; index2 < 4; index2++)
        my_array[index1][index2] = index2;
for (index1 = 0; index1 < 4; index1++)
{
    for (index2 = 0; index2 < 4; index2++)
        cout << my_array[index1][index2] << " ";
    cout << endl;
}
```

21. Write code that will fill the array a (declared below) with numbers typed in at the keyboard. The numbers will be input five per line, on four lines (although your solution need not depend on how the input numbers are divided into lines).

```
int a[4][5];
```

22. Write a function definition for a void function called echo such that the following function call will echo the input described in Self-Test Exercise 21 and will echo it in the same format as we specified for the input (that is, four lines of five numbers per line):

```
echo(a, 4);
```

## CHAPTER SUMMARY

- An array can be used to store and manipulate a collection of data that is all of the same type.
- The indexed variables of an array can be used just like any other variables of the base type of the array.
- A for loop is a good way to step through the elements of an array and perform some program action on each indexed variable.
- The most common programming error made when using arrays is attempting to access a nonexistent array index. Always check the first and last iterations of a loop that manipulates an array to make sure it does not use an index that is illegally small or illegally large.
- An array formal parameter is neither a call-by-value parameter nor a call-by-reference parameter, but a new kind of parameter. An array parameter is similar to a call-by-reference parameter in that any change that is made to the formal parameter in the body of the function will be made to the array argument when the function is called.

The indexed variables for an array are stored next to each other in the computer’s memory so that the array occupies a contiguous portion of memory. When the array is passed as an argument to a function, only the address of the first indexed variable (the one numbered 0) is given to the calling function. Therefore, a function with an array parameter usually needs another formal parameter of type `int` to give the size of the array.

When using a partially filled array, your program needs an additional variable of type `int` to keep track of how much of the array is being used.

To tell the compiler that an array argument should not be changed by your function, you can insert the modifier `const` before the array parameter for that argument position. An array parameter that is modified with a `const` is called a **constant array parameter**.

If you need an array with more than one index, you can use a multidimensional array, which is actually an array of arrays.

## Answers to Self-Test Exercises

- 1. The statement `int a[5];` is a declaration, where 5 is the number of array elements. The expression `a[4]` is an access into the array defined by the previous statement. The access is to the element having index 4, which is the fifth (and last) array element.

- 2. 
  - a. score
  - b. double
  - c. 5
  - d. 0 through 4
  - e. Any of `score[0]`, `score[1]`, `score[2]`, `score[3]`, `score[4]`

- 3. 
  - a. One too many initializers.
  - b. Correct. The array size is 4.
  - c. Correct. The array size is 4.

- 4. abc

- 5. 1.1 2.2 3.3  
  1.1 3.3 3.3  
  (Remember that the indexes start with 0, not 1.)

- 6. 2 4 6 8 10 12 14 16 18 0 4 8 12 16

- 7. The indexed variables of `sample_array` are `sample_array[0]` through `sample_array[9]`, but this piece of code tries to fill `sample_array[1]` through `sample_array[10]`. The index 10 in `sample_array[10]` is out of range.

- 8. There is an index out of range. When `index` is equal to 9, `index + 1` is equal to 10, so `a[index + 1]`, which is the same as `a[10]`, has an illegal index. The loop should stop with one less iteration. To correct the code, change the first line of the `for` loop to

`for (int index = 0; index < 9; index++)`

```
int i, a[20];
cout << "Enter 20 numbers:\n";
for (i = 0; i < 20; i++)
cin >> a[i];
```

- 10. The array will consume 14 bytes of memory. The address of the indexed variable `your_array[3]` is 1006.

- 11. The following function calls are acceptable:

tripler(number);
tripler(a[2]);
tripler(a[number]);

The following function calls are incorrect:

tripler(a[3]);
tripler(a);

The first one has an illegal index. The second has no indexed expression at all. You cannot use an entire array as an argument to `tripler`, as in the second call. The section “Entire Arrays as Function Arguments” discusses a different situation in which you can use an entire array as an argument.

- 12. The loop steps through indexed variables `b[1]` through `b[5]`, but 5 is an illegal index for the array `b`. The indexes are 0, 1, 2, 3, and 4. The correct version of the code is:

```
int b[5] = { 1, 2, 3, 4, 5 };
for (int i = 0; i < 5; i++)
tripler(b[i]);
```

```
void one_more(int a[], int size)
//Precondition: size is the declared size of the array a.
//a[0] through a[size - 1] have been given values.
//Postcondition: a[index] has been increased by 1
//for all indexed variables of a.
{
```
