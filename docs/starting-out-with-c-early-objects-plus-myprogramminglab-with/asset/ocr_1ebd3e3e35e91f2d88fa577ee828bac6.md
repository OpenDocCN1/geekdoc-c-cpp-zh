```
void outputSquares(Squares *sqPtr)
{
   cout << "The list of squares is: ";
   sqPtr->print();
}
int main()
{
   Squares sqs(5);
   cout << "The first 5 squares are: ";
   sqs.print();
   // Main allocates a Squares object
   Squares *sqPtr = new Squares(3);
   outputSquares(sqPtr);
   // Main deallocates the Squares object
   delete sqPtr;
   return 0;
}
```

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

Sometimes structures and classes contain pointers as members. For example, the following structure declaration has an int pointer member:

```
struct GradeInfo
{
   string name; // Student name
   int *testScores; // Dynamically allocated array
   double average; // Test average
};
```

It's important to remember that the structure pointer operator (->) is used to dereference a pointer to a structure or class object, not a pointer that is a member of a structure or class. If a program dereferences the testScores pointer in the structure in the example,