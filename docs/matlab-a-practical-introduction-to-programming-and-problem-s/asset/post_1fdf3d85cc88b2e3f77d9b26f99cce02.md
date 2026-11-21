
## THE PROGRAMMING CONCEPT

For example, to print all of the costs, a for loop could be used:

```
>> for i=1:3
fprintf('%f\n',packages(i).cost)
end
19.990000
5.990000
11.110000
```

## THE EFFICIENT METHOD

However, fprintf would do this automatically in MATLAB:

```
>> fprintf('%f\n',packages.cost)
19.990000
5.990000
11.110000
```

Using the dot operator in this manner to refer to all values of a field would result in the values being stored successively in the default variable ans since this method results in a comma-separated list:

```
>> packages.cost
ans =
19.9900

ans =
5.9900

ans =
11.1100
```

However, the values can all be stored in a vector:

```
>> pc = [packages.cost]
pc =
19.9900 5.9900 11.1100
```

Using this method, MATLAB allows the use of functions on all of the same fields within a vector of structures. For example, to sum all three cost fields, the vector of cost fields is passed to the sum function:

```
>> sum([packages.cost])
ans =
37.0900
```

For vectors of structures, the entire vector (e.g., packages) could be passed to a function, or just one element (e.g., packages(1)), which would be a structure, or a field within one of the structures (e.g., packages(2).price).

The following is an example of a function that receives the entire vector of structures as an input argument, and prints all of it in a nice table format.

```
printpackages.m

function printpackages(packstruct)
% printpackages prints a table showing all
% values from a vector of packages' structures
% Format: printpackages (package structure)

fprintf ('\nItem # Cost Price Code\n\n')
no_packs = length(packstruct);
for i = 1:no_packs
    fprintf ('%6d %6.2f %6.2f %3c\n', ...
        packstruct(i).itemno,
        packstruct(i).cost, ...
        packstruct(i).price, ...
        packstruct(i).code)
end
end
```

The function loops through all of the elements of the vector, each of which is a structure, and uses the dot operator to refer to and print each field. An example of calling the function follows:

```
>> printpackages(packages)

Item #   Cost   Price   Code

123      19.99  39.95   g
456      5.99   49.99   1
587      11.11  33.33   w
```

## PRACTICE 8.4

A silicon wafer manufacturer stores, for every part in their inventory, a part number, how many are in the factory, and the cost for each. First, create a vector of structs called parts so that when displayed it has the following values:

```
>> parts
parts =
1 x 3 struct array with fields:
    partno
    quantity
    costper
```

```
>> parts(1)
ans =
partno: 123
quantity: 4
costper: 33
>> parts(2)
ans =
partno: 142
quantity: 1
costper: 150
>> parts(3)
ans =
partno: 106
quantity: 20
costper: 7.5000
```

Next, write general code that will, for any values and any number of structures in the variable parts, print the part number and the total cost (quantity of the parts multiplied by the cost of each) in column format.

For example, if the variable parts stores the previous values, the result would be:

```
123 132.00
142 150.00
106 150.00
```

The previous example involved a vector of structs. In the next example, a somewhat more complicated data structure will be introduced: a vector of structs in which some fields are vectors themselves. The example is a database of information that a professor might store for her class. This will be implemented as a vector of structures. The vector will store all of the class information.

Every element in the vector will be a structure, representing all information about one particular student. For each student, the professor wants to store (for now, this would be expanded later):

- name (a string)
- university ID number
- quiz scores (a vector of four quiz scores)

The vector variable, called student, might look like the following:

| | name | id_no | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|---|
| 1 | C. Joe | 999 | 10.0 | 9.5 | 0.0 | 10.0 |
| 2 | Hernandez, Pete | 784 | 10.0 | 10.0 | 9.0 | 10.0 |
| 3 | Brownnose, Violet | 332 | 7.5 | 6.0 | 8.5 | 7.5 |

Each element in the vector is a struct with three fields (name, id_no, quiz). The quiz field is a vector of grades. The name field is a string.

This data structure could be defined as follows:

```
>> student(3) = struct('name','Brownnose,Violet',...
'id_no',332,'quiz',[7.5 6.8 7.5]);
>> student(1) = struct('name','C, Joe',...
'id_no',999,'quiz',[10 9.5 0 10]);
>> student(2) = struct('name','Hernandez, Pete',...
'id_no',784,'quiz',[10 10 9 10]);
```

Once the data structure has been initialized, in MATLAB we could refer to different parts of it. The variable student is the entire array; MATLAB just shows the names of the fields.

```
>> student
student =
1x3 struct array with fields:
    name
    id_no
    quiz
```

To see the actual values, one would have to refer to individual structures and/or fields.

```
>> student(1)
ans =
    name: 'C, Joe'
    id_no: 999
    quiz: [10 9.5000 0 10]
```

```
>> student(1).quiz
ans =
10.0000 9.5000 0 10.0000
```

```
>> student(1).quiz(2)
ans =
9.5000
```

```
>> student(3).name(1)
ans =
B
```

With a more complicated data structure like this, it is important to be able to understand different parts of the variable. The following are examples of expressions that refer to different parts of this data structure:

- student is the entire data structure, which is a vector of structs
- student(1) is an element from the vector, which is an individual struct
- student(1).quiz is the quiz field from the structure, which is a vector of doubles
- student(1).quiz(2) is an individual double quiz grade
- student(3).name(1) is the first letter of the third student's name

One example of using this data structure would be to calculate and print the quiz average for each student. The following function accomplishes this. The student structure, as defined before, is passed to this function. The algorithm in the function follows:

- Print column headings
- Loop through the individual students. For each,
  - Sum the quiz grades
  - Calculate the average
  - Print the student's name and quiz average

With the programming method, a second (nested) loop would be required to find the running sum of the quiz grades. However, as we have seen, the sum function can be used to sum the vector of all quiz grades for each student.

The function is defined as follows:

```
printAves.m
function printAves(student)
% This function prints the average quiz grade
% for each student in the vector of structs

fprintf('%-20s %-10s\n', 'Name', 'Average')
for i = 1:length(student)
    qsum = sum(student(i).quiz);
    no_quizzes = length(student(i).quiz);
    ave = qsum / no_quizzes;
    fprintf('%-20s %11f\n', student(i).name, ave);
end
```

Here is an example of calling the function:

```
>> printAves(student)
             Name      Average
C, Joe      7.4
Hernandez, Pete   9.8
Brownnose, Violet 7.4
```

## 8.2.5 Nested structures

A nested structure is a structure in which at least one member is itself a structure. For example, a structure for a line segment might consist of fields representing the two points at the ends of the line segment. Each of these points would be represented as a structure consisting of the x and y coordinates.

| | endpoint1 | | endpoint2 |
|---|---|---|---|
| x | y | x | y |
| 2 | 4 | 1 | 6 |

This shows a structure variable called lineseg that has two fields, endpoint1 and endpoint2. Each of these is a structure consisting of two fields, x and y.

One method of defining this is to nest calls to the struct function:

```
>> lineseg = struct('endpoint1',struct('x',2,'y',4), ...
'endpoint2',struct('x',1,'y',6))
```

This method is the most efficient.

Another method would be to create structure variables first for the points, and then use these for the fields in the struct function (instead of using another struct function).

```
>> pointone = struct('x', 5, 'y', 11);
>> pointtwo = struct('x', 7, 'y', 9);
>> lineseg = struct('endpoint1', pointone,...
'endpoint2', pointtwo);
```

A third method, the least efficient, would be to build up the nested structure one field at a time. Since this is a nested structure with one structure inside of another, the dot operator must be used twice here to get to the actual x and y coordinates.

```
>> lineseg.endpoint1.x = 2;
>> lineseg.endpoint1.y = 4;
>> lineseg.endpoint2.x = 1;
>> lineseg.endpoint2.y = 6;
```

Once the nested structure has been created, we can refer to different parts of the variable lineseg. Just typing the name of the variable shows only that it is a structure consisting of two fields, endpoint1 and endpoint2, each of which is a structure.

```
>> lineseg
lineseg =
  endpoint1: [1x1 struct]
  endpoint2: [1x1 struct]
```

Typing the name of one of the nested structures will display the field names and values within that structure:

```
>> lineseg.endpoint1
ans =
  x: 2
  y: 4
```
