# Program 10-18 (continued)

```
46 void outputSquares(Squares *sqPtr)
47 {
48     cout << "The list of squares is: ";
49     sqPtr->print();
50
51 }
52 int main()
53 {
54     Squares sqs(5);
55     cout << "The first 5 squares are: ";
56     sqs.print();
57
58     // Main allocates a Squares object
59     Squares *sqPtr = new Squares(3);
60     outputSquares(sqPtr);
61     // Main deallocates the Squares object
62     delete sqPtr;
63
64     return 0;
65 }
```

# Program Output

```
Construct an object of size 5
The first 5 squares are: 1 4 9 16 25
Construct an object of size 3
The list of squares is: 1 4 9
Destructor for object of size 3
Destructor for object of size 5
```

Everything we have said in this section applies to structures as well.

# 10.12 Focus on Software Engineering:
Selecting Members of Objects

Sometimes structures and classes contain pointers as members. For example, the following
structure declaration has an int pointer member:

```
struct GradeInfo
{
    string name;    // Student name
    int *testScores;// Dynamically allocated array
    double average; // Test average
};
```

It's important to remember that the structure pointer operator (->) is used to dereference
a pointer to a structure or class object, not a pointer that is a member of a structure or
class. If a program dereferences the testScores pointer in the structure in the example,