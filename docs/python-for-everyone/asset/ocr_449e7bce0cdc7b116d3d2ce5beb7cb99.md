# Step 3 Repeat the process for each student.

Because we are computing the average exam grade for multiple students, we must repeat the task in Step 2 for each student. Because we do not know how many students there are, we will use a while loop with a sentinel value. But what should the sentinel be? For simplicity, it can be based on a simple yes or no question. After the user enters the grades for a student, we can prompt the user whether they wish to enter grades for another student:

```
moreGrades = input("Enter exam grades for another student (Y/N)? ")
moreGrades = moreGrades.upper()
```

A no response serves as the terminating condition. Thus, each time the user enters "Y" at the prompt, the loop will be executed again.

We will use a loop condition set to moreGrades == "y", and initialize the loop variable to contain the string "y". This allows the loop to be executed at least once so the user can enter the grades for the first student before being prompted for a yes or no response.

```
moreGrades = "y"
while moreGrades == "y" :
    Enter grades for one student.
    Compute average grade for one student.
    moreGrades = input("Enter exam grades for another student (Y/N)? ")
    moreGrades = moreGrades.upper()
```

# Step 4 Implement your solution in Python.

Here is the complete program:

```
ch04/examaverages.py
1 ##
2 # This program computes the average exam grade for multiple students.
3 #
4 #
5 # Obtain the number of exam grades per student.
6 numExams = int(input("How many exam grades does each student have? "))
7 #
8 # Initialize moreGrades to a non-sentinel value.
9 moreGrades = "y"
10 #
11 # Compute average exam grades until the user wants to stop.
12 while moreGrades == "y" :
13     # Compute the average grade for one student.
14     print("Enter the exam grades.")
15     total = 0
16     for i in range(1, numExams + 1) :
17         score = int(input("Exam %d: " % i)) # Prompt for each exam grade.
18         total = total + score
19     #
20     average = total / numExams
21     print("The average is %.2f" % average)
22 #
23 # Prompt as to whether the user wants to enter grades for another student.
24 moreGrades = input("Enter exam grades for another student (Y/N)? ")
25 moreGrades = moreGrades.upper()
```