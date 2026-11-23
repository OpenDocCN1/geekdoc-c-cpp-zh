# DISPLAY 7.14 Two-Dimensional Array (part 3 of 3)

```
cout << setw(10) << st_num
<< setw(5) << st_ave[st_num - 1] << " < ";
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

# Sample Dialogue

<The dialogue for filling the array grade is not shown.>

| Student | Ave | Quizzes |
|---|---|---|
| 1 | 10.0 | 10 10 10 |
| 2 | 1.0 | 2 0 1 |
| 3 | 7.7 | 8 6 9 |
| 4 | 7.3 | 8 4 10 |
| Quiz averages = | | 7.0 5.0 7.5 |

# DISPLAY 7.15 The Two-Dimensional Array grade

![](bbox=[0.1, 0.635, 0.8, 0.92])