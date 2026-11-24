This data structure can be visualized as shown in FIGURE 11.8.

An element of gradeBook is selected by an index. For example, gradeBook[2] is the third component in the array gradeBook. Each component of gradeBook is a record of type StudentRec. To access the course grade of the third student, for example, we use the following expression:

```
gradeBook[2].courseGrade
```

Specifies third record in array gradeBook

Specifies courseGrade member in record gradeBook[2]

The record component gradeBook[2].examScore is an array. We can access the individual elements in this component just as we would access the elements of any other array: We give the name of the array followed by the index, which is enclosed in brackets:

```
gradeBook[2].examScore[0]
```

Specifies third record in array gradeBook

Specifies examScore member (an array)

Specifies first score in examScore member

![](bbox=[0.22, 0.55, 0.78, 0.77])

FIGURE 11.8 gradeBook Array with Records as Elements

The next step is to write a function that reads values from a file into the fields of the records. The file name and the record are parameters of the function. Both must be reference parameters: Files are always passed by reference, and we