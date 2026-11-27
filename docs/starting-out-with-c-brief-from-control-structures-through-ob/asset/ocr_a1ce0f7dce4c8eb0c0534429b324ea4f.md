# **Program 11-9** (continued)

```
37 //**********************************************************************
38 // Definition of function getData. Uses a pointer to a *
39 // Student structure variable. The user enters student *
40 // information, which is stored in the variable. *
41 //**********************************************************************
42
43 void getData(Student *s)
44 {
45 // Get the student name.
46 cout << "Student Name: ";
47 cin.getline(s->name, NAME_LENGTH);
48
49 // Get the student ID number.
50 cout << "Student ID Number: ";
51 cin >> s->idNum;
52
53 // Get the credit hours enrolled.
54 cout << "Credit Hours Enrolled: ";
55 cin >> s->creditHours;
56
57 // Get the GPA.
58 cout << "Current GPA: ";
59 cin >> s->gpa;
60 }
```

# **Program Output with Example Input Shown in Bold**

```
Enter the following student data:
Student Name: **Frank Smith [Enter]**
Student ID Number: **4876 [Enter]**
Credit Hours Enrolled: **12 [Enter]**
Current GPA: **3.45 [Enter]**

Here is the student data you entered:
Name: Frank Smith
ID Number: 4876
Credit Hours: 12
GPA: 3.45
```

# # Dynamically Allocating a Structure

You can also use a structure pointer and the new operator to dynamically allocate a structure. For example, the following code defines a Circle pointer named cirPtr and dynamically allocates a Circle structure. Values are then stored in the dynamically allocated structure's members.

```
Circle *cirPtr; // Define a Circle pointer
cirPtr = new Circle; // Dynamically allocate a Circle structure
cirPtr->radius = 10; // Store a value in the radius member
cirPtr->diameter = 20; // Store a value in the diameter member
cirPtr->area = 314.159; // Store a value in the area member
```