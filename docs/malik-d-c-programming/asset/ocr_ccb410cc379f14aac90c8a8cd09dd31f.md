```
int main()
{
    //Declare variables; Step 1
    ifstream inFile;
    ofstream outFile;

    double test1, test2, test3, test4, test5;
    double average;

    string firstName;
    string lastName;

    inFile.open("test.txt");    //Step 2
    outFile.open("testavg.out");    //Step 3

    outFile << fixed << showpoint;    //Step 4
    outFile << setprecision(2);    //Step 4

    cout << "Processing data" << endl;

    inFile >> firstName >> lastName;    //Step 5
    outfile << "Student name: " << firstName
           << " " << lastName << endl;    //Step 6

    inFile >> test1 >> test2 >> test3
           >> test4 >> test5;    //Step 7
    outfile << "Test scores: " << setw(6) << test1
           << setw(6) << test2 << setw(6) << test3
           << setw(6) << test4 << setw(6) << test5
           << endl;    //Step 8

    average = (test1 + test2 + test3 + test4
             + test5) / 5.0;    //Step 9

    outfile << "Average test score: " << setw(6)
           << average << endl;    //Step 10

    inFile.close();    //Step 11
    outfile.close();    //Step 11

    return 0;
}
```

# Sample Run:

Input File (contents of the file test.txt):

Andrew Miller 87.50 89 65.75 37 98.50

Output File (contents of the file testavg.out):

Student name: Andrew Miller

Test scores: 87.50 89.00 65.75 37.00 98.50

Average test score: 75.55