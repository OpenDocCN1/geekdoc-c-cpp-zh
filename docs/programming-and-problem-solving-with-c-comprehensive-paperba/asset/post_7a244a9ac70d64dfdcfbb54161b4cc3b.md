
```cpp
const int MAX_STUDENTS = 150;
enum GradeType {A, B, C, D, F};
struct StudentRec
{
   string stuName;
   float gpa;
   int examScore[4];
   GradeType courseGrade;
};
StudentRec gradeBook[MAX_STUDENTS];
int main()
{
}
```

This data structure can be visualized as shown in FIGURE 11.8.

An element of gradeBook is selected by an index. For example, gradeBook[2] is the third component in the array gradeBook. Each component of gradeBook is a record of type StudentRec. To access the course grade of the third student, for example, we use the following expression:

```
gradeBook[2].courseGrade
```

Specifies third record in array gradeBook
Specifies courseGrade member in record gradeBook[2]

The record component gradeBook[2].examScore is an array. We can access the individual elements in this component just as we would access the elements of any other array: We give the name of the array followed by the index, which is enclosed in brackets.

```
gradeBook[2].examScore[0]
```

Specifies third record in array gradeBook
Specifies examScore member (an array)
Specifies first score in examScore member

![](img/072322c3be4443731901ac3fb2a79d1a_569_0.png)

The next step is to write a function that reads values from a file into the fields of the records. The file name and the record are parameters of the function. Both must be reference parameters. Files are always passed by reference, and we are sending back values to the calling code through the record.

```cpp
void ReadValues(ifstream& inFile, StudentRec& record)
{
    char letter;
    char throwAway;
    getline(inFile, record.stuName);
    inFile >> record.gpa >> record.examScore[0]
        >> record.examScore[1] >> record.examScore[2]
        >> record.examScore[3] >> letter;
    inFile.get(throwAway); // Convert from char to GradeType
    switch (letter)
    {
        case 'A' : record.courseGrade = A;
                   break;
        case 'B' : record.courseGrade = B;
                   break;
        case 'C' : record.courseGrade = C;
                   break;
        case 'D' : record.courseGrade = D;
                   break;
        case 'F' : record.courseGrade = F;
                   break;
    }
}
```

The only tricky part is getting past the eoln at the end of each student's entry. This eoln follows the letter grade entered as a character. We can't use regular character read operation because it returns the first letter of the next student's name. Instead, we must use inFile.get().

The function to write each student's record is a mirror image of the input function.

```cpp
void PrintValues(ofstream& outFile, StudentRec& record)
{
    outFile << record.stuName << endl;
    outFile << record.gpa << " " << record.examScore[0] << " "
        << record.examScore[1] << " "
        << record.examScore[2] << " "
        << record.examScore[3] << " ";
    switch (record.courseGrade)
    {
        case A : outFile << 'A';
                 break;
        case B : outFile << 'B';
                 break;
        case C : outFile << 'C';
                 break;
        case D : outFile << 'D';
                 break;
        case F : outFile << 'F';
                 break;
    }
    outFile << endl;
}
```

Now we must create a main program that uses these two functions to input the file of records, store them into an array, and print them on an output file.

```cpp
int main()
{
    StudentRec record[MAX_STUDENTS];
    ofstream outFile;
    outFile.open("rec.out");
    ifstream inFile;
    inFile.open("rec.in");
    for (int count = 0; count < MAX_STUDENTS; count++)
        inFile >> record[count];
    for (int count = 0; count <= MAX_STUDENTS; count++)
        PrintValues(outFile, record[count]);
    inFile.close();
    outFile.close();
    return 0;
}
```

Here is an input file and the resulting output file. The constant for MAX_STUDENTS was changed to 5 for this run (for obvious reasons).

```
Mary Abbott
3.4 80 90 66 B
Bob Baker
4.0 90 90 95 A
Sam Carter
2.0 70 70 65 C
Bill Dansk
3.0 65 50 60 70 D
JoEllen Zureck
1.9 90 95 80 99 A
```

```
Mary Abbott
3.4 80 90 60 99 B
Bob Baker
4.0 90 90 90 95 A
Sally Carter
2.0 70 70 70 65 C
Bill Dansk
3.0 65 50 60 70 D
JoEllen Zureck
1.9 90 95 80 99 A
```

- 11.2.1 How would you access the third letter in a string data member (called `street`) of a struct variable that is the twelfth element of an array called `mailList`? (pp. 541–542)
- 11.2.2 Imagine we are extending a web browser with functionality that requires an array of records to maintain the coordinates for HTML elements in the browser window. How might you declare the struct representing coordinates and an array of 1000 elements for holding these records? (pp. 541–542)

## 11.3 Special Kinds of Array Processing

Two types of array processing occur especially often: using only part of the declared array (a subarray) and using index values that have specific meaning within the problem (indexes with semantic content). We describe both of these methods briefly here and give further examples in the remainder of the chapter.

### Subarray Processing

The size of an array—the declared number of array components—is established at compile time. We have to declare an array to be as big as it will ever need to be. Because the exact number of values to be put into the array often depends on the data itself, however, we may not fill all of the array components with values. The problem is that to avoid processing empty positions in the array, we must keep track of how many components are actually filled.

As values are put into the array, we keep a count of how many components are filled. We then use this count to process only those components that have values stored in them; any remaining places are not processed. For example, if there were 250 students in a class, a program to analyze test grades would set aside 250 locations for the grades. However, some students might be absent on the day of the test. So the number of test grades must be counted, and that number—rather than 250—is used to control the processing of the array.

If the number of data items actually stored in an array is less than its declared size, functions that receive array parameters must also receive the number of data items as a parameter. We handled this task in the `zeroOut` function by passing the array and the number of elements as two parameters. However, there is a better way: The array and the number of actual items in the array can be bound together in a record.

Consider, for example, the collection of student records. We could change the problem a little and say that the actual number of student records is not known. The reading loop would be an eof loop rather than a For loop. Let's expand ReadValues and PrintValues to take the record containing the array and the number of items rather than just the array. Thus the loops would be found within the functions, not in main.

Here is the complete program with these changes. The definition of the data structure and the function prototypes are highlighted.

![](img/072322c3be4443731901ac3fb2a79d1a_573_0.png)

```cpp
void ReadValues(ifstream& inFile, GradeBook& book)
{
   char letter;
   char throwAway;
   int count = 0;
   getline(inFile, book.grades[count].stuName);
   while (inFile)
   {
      inFile >> book.grades[count].gpa
         >> book.grades[count].examScore[0]
         >> book.grades[count].examScore[1]
         >> book.grades[count].examScore[2]
         >> book.grades[count].examScore[3] >> letter;

      inFile.get(throwAway);
      switch (letter)
      {
         case 'A' : book.grades[count].courseGrade = A;
            break;
         case 'B' : book.grades[count].courseGrade = B;
            break;
         case 'C' : book.grades[count].courseGrade = C;
            break;
         case 'D' : book.grades[count].courseGrade = D;
            break;
         case 'F' : book.grades[count].courseGrade = F;
            break;
      }
      count++;
      getline(inFile, book.grades[count].stuName);
   }
   book.numElements = count;
}
/**********************************************************************/
```

```cpp
void PrintValues(ofstream& outFile, GradeBook& book)
{
   for (int count = 0; count < book.numElements; count++)
   {
      outFile << book.grades[count].stuName << endl;
      outFile << book.grades[count].gpa << ' '
         << book.grades[count].examScore[0] << ' '
         << book.grades[count].examScore[1] << ' '
         << book.grades[count].examScore[2] << ' '
         << book.grades[count].examScore[3] << ' ';
      switch (book.grades[count].courseGrade)
      {
         case A : outFile << 'A';
            break;
         case B : outFile << 'B';
            break;
         case C : outFile << 'C';
            break;
         case D : outFile << 'D';
            break;
      }
   }
}
```
