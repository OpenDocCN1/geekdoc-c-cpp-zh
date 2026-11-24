```
float gpa;
};
```

This **struct** defines a student with an ID, name, and GPA. Now, let's create an array of these structures to represent our database:

```
struct Student database[100]; // Assuming a maximum of 100
students
int numStudents = 0; // Variable to keep track of the number of
students in the database
```

# 2. File Storage:

Next, we need to store and retrieve data. File handling in C
is essential for this purpose. We'll use a simple text file to
store our student records. Let's create functions to save and
load data:

```
void saveDataToFile() {
FILE *file = fopen("students.txt", "w");
if (file == NULL) {
printf("Error opening file for writing.\n");
return;
}

for (int i = 0; i < numStudents; i++) {
fprintf(file, "%d %s %.2f\n", database[i].id,
database[i].name, database[i].gpa);
}
fclose(file);
}

void loadDataFromFile() {
FILE *file = fopen("students.txt", "r");
if (file == NULL) {
printf("Error opening file for reading.\n");
return;
}

while (fscanf(file, "%d %s %f", &database[numStudents].id,
database[numStudents].name, &database[numStudents].gpa) != EOF) {
```