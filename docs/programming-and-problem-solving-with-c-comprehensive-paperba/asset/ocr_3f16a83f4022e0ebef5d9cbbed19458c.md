```
case F : outFile << 'F';
    break;
}
outFile << endl;
}
```

Now we must create a main program that uses these two functions to input the file of records, store them into an array, and print them on an output file.

```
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