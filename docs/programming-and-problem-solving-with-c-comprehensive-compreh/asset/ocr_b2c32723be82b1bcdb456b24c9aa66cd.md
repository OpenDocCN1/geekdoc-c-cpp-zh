setting a flag to be tested at the start of the next iteration. 6.3.4 Both. 6.3.5 while (count < 10 && !found)

```
6.3.6 count = 1;
found = false;
cin >> inData;
while (count <= 10 && !found && cin)
{
 count++;
 found = inData == 0;
 cin >> inData;
}
```

```
6.3.7 onesCount = 0;
sum = 0;
count = 1;
found = false;
cin >> inData;
while (count <= 10 && !found && cin)
{
 if (inData == 1)
 onesCount++;
 sum = sum + inData;
 count++;
 found = inData == 0;
 cin >> inData;
}
```

6.4.1 An event-controlled loop. (The events would be the input of the number, or reaching end-of-file).

```
6.4.2 count = 1;
found = false;
while (count <= 10 && !found)
{
 count++;
 found = inData == 0;
}
```

6.4.3 What is the condition that ends the loop?, 2. How should the condition be initialized?, 3. How should the condition be updated?, 4. What is the process being repeated?, 5. How should the process be initialized?, 6. How should the process be updated?, 7. What is the state of the program on exiting the loop?

```
6.4.4 lineCount = 0;
while (inFile.get(inChar))
{
 if (inChar == '\n')
 lineCount++;
```

```
6.5.1 while (inFile.get(inChar))
{
 count = 0;
 while (inFile && inChar != '\n')
 {
 count++;
 inFile.get(inChar);
 }
 cout << "Line " << lineCount << ": " << count << endl;
 lineCount++;
```

6.5.2 complexity. 6.5.3 The total number of steps required to execute an algorithm. 6.5.4 Nest it within a counting loop that counts from 1 to 5.

# Exam Preparation Exercises

+   1. The While statement exits when the termination condition becomes true. True or false?

+   2. The body of the While statement is always executed at least once. True or