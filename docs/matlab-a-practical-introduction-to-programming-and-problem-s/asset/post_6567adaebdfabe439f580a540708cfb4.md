
>> compnumstruct
Enter the real part: 2.1
Enter the imaginary part: 3.3
The complex number is 2.1 + i3.3

14. Modify the preceding script to call a function to prompt the user for the real and imaginary parts of the complex number, and also call a function to print the complex number.

15. Given a vector of structures defined by the following statements:

```
kit(2).sub.id = 123;
kit(2).sub.wt = 4.4;
kit(2).sub.name = 'a';
kit(2).name = "xyz";
kit(2).lens = [4 7];
kit(2).lens = {'rest'};
kit(1).lens = 5.6;
kit(1).sub.id = 33;
kit(1).sub.wt = 11.11;
kit(1).sub.code = 'q';
```

Which of the following expressions are valid? If the expression is valid, give its value. If it is not valid, explain why.

- kit(1).sub
- kit(2).lens
- kit(1).code
- kit(2).sub.id == kit(1).sub.id
- strfind(kit(1).name, 's')

16. Create a vector of structures experiments that stores information on subjects used in an experiment. Each structure has four fields: num, name, weights, and height. The field num is an integer, name is a string, weights is a vector with two values (both of which are double values), and height is a struct with the fields feet and inches (both of which are integers). The following is an example of what the format might look like.

### experiments

| | num | name | weights | | height | |
|---|---|---|---|---|---|---|
| | | | 1 | 2 | feet | inches |
| 1 | 33 | Joe | 200.34 | 202.45 | 5 | 6 |
| 2 | 11 | Sally | 111.45 | 111.11 | 7 | 2 |

Write a function *printths* that will receive a vector in this format and will print the height of each subject in inches. This function calls another function *howhigh* that receives a height struct and returns the total height in inches. This function could also be called separately. Here is an example of calling the *printths* function (assuming the preceding data), which calls the *howhigh* function:

```
>> printths(experiments)
Joe is 66 inches tall
Sally is 86 inches tall
```

Here is an example of calling just the *howhigh* function:

```
>> howhigh(experiments(2).height)
ans =
86
```

17. Create a data structure to store information about the elements in the periodic table of elements. For every element, store the name, atomic number, chemical symbol, class, atomic weight, and a seven-element vector for the number of electrons in each shell. Create a structure variable to store the information. An example for lithium follows:

```
Lithium 3 Li alkali_metal 6.94 2 1 0 0 0 0 0
```

18. In chemistry, the pH of an aqueous solution is a measure of its acidity. A solution with a pH of 7 is said to be neutral, a solution with a pH greater than 7 is *basic*, and a solution with a pH less than 7 is *acidic*. Create a vector of structures with various solutions and their pH values. Write a function that will determine acidity. Add another field to every structure for this.

19. A team of engineers is designing a bridge to span the Podunk River. As part of the design process, the local flooding data must be analyzed. The following information on each storm that has been recorded in the last 40 years is stored in a file: a code for the location of the source of the data, the amount of rainfall (in inches), and the duration of the storm (in hours), in that order. For example, the file might look like this:

```
321 2.4 1.5
111 3.3 12.1
etc.
```

- Create a data file. Write the first part of the program: design a data structure to store the storm data from the file, and also the intensity of each storm. The intensity is the rainfall amount divided by the duration. Write a function to read the data from the file (use *load*), copy from the matrix into a vector of structs, and then calculate the intensities. Write another function to print all of the information in a neatly organized table.

- Add a function to the program to calculate the average intensity of the storms.

Add a function to the program to print all of the information given on the most intense storm. Use a subfunction for this function that will return the index of the most intense storm.

20. A script stores information on potential subjects for an experiment in a vector of structures called subjects. The following shows an example of what the contents might be:

```
>> subjects
subjects =
1x3 struct array with fields:
  name
  sub_id
  height
  weight
>> subjects(1)
ans =
  name: 'Joey'
  sub_id: 111
  height: 6.7000
  weight: 222.2000
```

For this particular experiment, the only subjects who are eligible are those whose height or weight is lower than the average height or weight of all subjects. The script will print the names of those who are eligible. Create a vector with sample data in a script, and then write the code to accomplish this. Don't assume that the length of the vector is known; the code should be general.

21. Quiz data for a class is stored in a file. Each line in the file has the student ID number (which is an integer) followed by the quiz scores for that student. For example, if there are four students and three quizzes each, the file might look like this:

```
44   7   7.5   8
33   5.5 6   6.5
37   8   8   8
24   6   7   8
```

First create the data file, and then store the data in a script in a vector of structures. Each element in the vector will be a structure that has two members: the integer student ID number and a vector of quiz scores. The structure will look like this:

| | id_no | quiz 1 | 2 | 3 |
|---|---|---|---|---|
| 1 | 44 | 7 | 7.5 | 8 |
| 2 | 33 | 5.5 | 6 | 6.5 |
| 3 | 37 | 8 | 8 | 8 |
| 4 | 24 | 6 | 7 | 8 |

To accomplish this, first use the load function to read all the information from the file into a matrix. Then, using nested loops, copy the data into a vector of structures as specified. Then, the script will calculate and print the quiz average for each student. For example, for the previous file:

| Student | Quiz Ave |
|---|---|
| 44 | 7.50 |
| 33 | 6.00 |
| 37 | 8.00 |
| 24 | 7.00 |

- 22. Create a nested structure to store a person's name, address, and phone numbers. The structure should have three fields for the name, address, and phone. The address fields and phone fields will be structs.

- 23. Design a nested structure to store information on constellations for a rocket design company. Each structure should store the constellation's name and information on the stars in the constellation. The structure for the star information should include the star's name, core temperature, distance from the sun, and whether it is a binary star or not. Create variables and sample data for your data structure.

To remain competitive every manufacturing enterprise must maintain strict quality control measures. Extensive testing of new machines and products must be incorporated into the design cycle. Once manufactured, rigorous testing for imperfections and documentation is an important part of the feedback loop for the next design cycle.

- 24. Quality control involves keeping statistics on the quality of products. A company tracks its products and any failures that occur. For every imperfect part, a record is kept that includes the part number, a character code, a string that describes the failure, and the cost of both labor and material to fix the part. Create a vector of structures and create sample data for this company. Write a script that will print the information from the data structure in an easy-to-read format.

- 25. A manufacturer is testing a new machine that mills parts. Several trial runs are made for each part, and the resulting parts that are created are weighed. A file stores, for every part, the part identification number, the ideal weight for the part, and also the weights from five trial runs of milling this part. Create a file in this format. Write a script that will read this information and store it in a vector of structures. For every part print whether the average of the trial weights was less than, greater than, or equal to the ideal weight.

- 26. Create a data structure to store information on the planets in our solar system. For every planet, store its name, distance from the sun, and whether it is an inner planet or an outer planet.

- 27. Write a script that creates a vector of line segments (where each is a nested structure as shown in this chapter). Initialize the vector using any method. Print a table showing the values, such as shown in the following:
