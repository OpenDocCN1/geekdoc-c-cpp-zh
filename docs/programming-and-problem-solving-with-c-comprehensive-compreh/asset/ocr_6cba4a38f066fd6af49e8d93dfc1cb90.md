```
grade[idNumber] = Assigns the character 'C' to the component of grade indexed by
'C'; idNumber (that is, by 5).
for ((idNumber = 0; idNumber < NUM_STUDENTS; idNumber++)
    cout << grade[idNumber];
Loops through the grade array, printing each component. For
this loop, the output would be FBCAFCAACB.
for ((idNumber = 0; idNumber < NUM_STUDENTS; idNumber++)
    cout << "Student " << idNumber
<< " Grade " << grade[idNumber] << endl;
Loops through grade, printing each component in a more
readable form.
```

In the last example, idNumber is used as the index, but it also has semantic content—it is the student's identification number. Here is the output of executing the code:
Student 0 Grade F
Student 1 Grade B
...
Student 9 Grade B

Here is one last example. Suppose we want to count the occurrences of characters within a text. We can set up an array of 26 positions in which each position serves as a counter for one letter in the alphabet (uppercase or lowercase). Because array indexes must be integral values, we can't use a letter as an index, so how will we recognize a letter? Use an If statement with 25 tests? No, fortunately, there is a better way.

Recall that in ASCII (or Unicode) the uppercase letters are in order and the lowercase letters are in order. If we subtract 'A' from any uppercase letter, we get the letter's position in the collating sequence. Likewise, if we subtract 'a' from any lowercase letter, we get its position in the collating sequence. That is,

![](bbox=[0.12, 0.59, 0.88, 0.86])

FIGURE 11.7 counters Array