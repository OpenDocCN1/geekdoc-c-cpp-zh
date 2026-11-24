
## Deleting a Dictionary Entry

While deletion in a regular dictionary doesn't make sense all that often because words don't usually cease to exist, in many contexts deleting items from a dictionary makes sense. For example, if we are no longer friends with someone, we may want to delete their entry from our phone book. We can accomplish this with the del command. We follow the keyword del with the name of our dictionary indexed at the entry we want to delete. This following trace through in IDLE illustrates the use of the del command:

```
>>> phonebook = {'Adam':5551234, 'Carol':5559999}
>>> phonebook['Bob'] = 5556666
>>> phonebook
{'Bob': 5556666, 'Carol': 5559999, 'Adam': 5551234}
>>> phonebook['Adam'] = 5557654
>>> phonebook['Adam']
5557654
>>> del phonebook['Adam']
>>> phonebook
{'Bob': 5556666, 'Carol': 5559999}
```

## 4.5 Reading Input from a File

### Motivation

Up until now, we've read in all of our input from the keyboard. But imagine that you wanted to read in 1000 food items and put them all in a list! It would be rather tedious to physically type in all of that information. Secondly, quite a bit of information already exists electronically in various types of files. In this section, we'll learn how to read in information from a standard text file. (Note: Many common files you may use, such as Word documents or Excel spreadsheets are NOT text documents. They have their own complicated file formats. Text files are ones you can create in simple text editors by simply typing regular keys without any special features, such as bolding text, different fonts, etc.)

### Opening a File

In order to open a file in Python, all you have to use is the open function. The following opens the file numbers.txt to read from:

```
myFile = open("numbers.txt", "r")
```

It's important to note that this ONLY works if the file from which you are reading is in the same directory as your python program. If it is not, then you have to provide the entire path to the file inside of the double quotes as well.

Once the file is open, Python provides us two ways in which we can read in the contents of the file. The first method, which will probably be used a majority of the time, is to read in the file, one line at a time. The method that reads in a single line is the readline method.

Let's say that the file numbers.txt has a single integer, n, on the first line, indicating the number of values appear in the file, subsequently. Then, following this line, we'll have n lines, with one number each. For now, let's assume our goal is simply to add all of the numbers in the file (except for the first one, which is indicating the number of numbers.)

The readline function returns a string storing the contents of the whole line. Thus, in order to truly read in the value on the first line of the file, we have to call two functions as follows:

```
numValues = int(myFile.readline())
```

Python knows WHERE to read from because we called the readline method on the file object, myFile, that we had previously initialized. This instructs Python to read an entire line from the designated file. Since this is the very first readline after the file was opened, it will read in the first line of the file. We then take that string and convert it to an integer using the int function. Then, this gets stored in the variable numValues.

A sample input file may contain the following contents:

- 5
- 27
- 16
- 22
- 25
- 14

Now that we know how to read in one integer on a line by itself, we can repeat this task appropriately to finish our program so that it sums up all the numbers in the file and prints this number to the screen:

```
def main():
    myFile = open("numbers.txt", "r")
    numValues = int(myFile.readline())

    sum = 0
    for i in range(numValues):
        num = int(myFile.readline())
        sum = sum + num
print("The total was ",sum,".",sep="")
myFile.close()
```

main()

When running this program, using the sample file given above as numbers.txt, we get the following output:

The total was 104.

### Example Reading from a File with Multiple Items on One Line

In the previous example, we were only able to read in one item per line, since we were forced to read in the whole line all at once. However, in many text files, more than one item is contained on a single line. Luckily, there's a method for strings that allows us to easily read in more than one piece of information on a line, called the split method. The split method will "split" a string into separate items (each of these items must be separated by spaces or tabs), and then return all of the items in a list.

Before we try a full program that utilizes this capability, let's look at a couple lines typed in the IDLE interpreter so we can understand the split method:

```
>>> sentence = "sally goes to the store."
>>> words = sentence.split()
>>> words
['sally', 'goes', 'to', 'the', 'store.']
>>> for i in range(len(words)):
...     print("word",i+1,"is",words[i])
...
word 1 is sally
word 2 is goes
word 3 is to
word 4 is the
word 5 is store.
>>>
```

Thus, if we read a line from a file that has more than one item, we can simply split the string and store the contents into a list. From there, we can access each component one by one. One detail we need to worry about is that we need to know the type of each item, so that we can convert it from a string (which is how it's stored in the list) to whichever type is necessary.

Let's look at a program that reads in a file that has more than one piece of information on a line:

Consider the problem of calculating grades for a class. Typically, a teacher will have several assignments and each assignment will be worth a percentage of the course grade. For example, if the homework is worth 20%, two exams are worth 25% and the final exam is worth 30% and a student scored 90, 80, 100, and 85 on these assignments respectively, we can calculate her final grade as follows:

```
.20*90+.25*80+.25*100+.30*85=85.95
```

Essentially, we multiply each grade (out of 100) by its relative weight and add the results together. The relative weights must add up to 1 (100% of the course grade).

In this problem, we'll assume a class has four students we need to average. Our input file will tell us what percentage each grade is worth, the number of students in the class, and each student's grades. In particular, the input file format will be as follows:

The first line of the input file has a single positive integer, n, on it, representing the number of students in the class. The second line of the input file will contain 4 positive real numbers representing the proportion of the class grade for the four assignments. Each of these will be separated by spaces and each is guaranteed to add up to 1. The following n lines will each contain four positive integers in between 0 and 100, inclusive, representing the grades on the four assignments, respectively for that student.

Consider an input file with the following contents:

```
5
.6 .1 .1 .2
100 50 70 80
85 90 90 90
78 100 100 100
83 0 100 95
99 92 45 88
```

This file stores information about five students. The second student got an 85% on the first assignment, worth 60% of the course grade and 90% on the rest of her assignments. The third student, got a 75% on the assignment worth 60% of the class and got 100% on the rest of his assignments, and so on.

Our task will be to write a program that prints out the course average for each student. The output should include one line per student with the following format:

student #k: A

where k is the number of the student, starting with 1, and A is their average in the class.

Let's break our task down into smaller pieces:

- 1) Read in the number of students.
- 2) Read in the weights of each assignment and store into a list (of floats).
- 3) Go through each student
  - a) Read in all of the grades and store into a list (of ints).
  - b) Create a variable to store their grade and set it to zero.
  - c) Go through each grade:
    - i) Multiply this grade by the corresponding weight and add to the grade.
  - d) Print out this student's average.

For the purposes of this program, we will read the input from the file grades.txt. Now that we've planned our program, let's take a look at it.

```
def main():

    myFile = open('grades.txt', 'r')

    # Read in the number of students and weights.
    numStudents = int(myFile.readline())
    weights = myFile.readline().split()

    # Go through each student.
    for i in range(numStudents):

        # Store their grades.
        allgrades = myFile.readline().split()

        # Add up each grade's contribution.
        grade = 0
        for j in range(len(weights)):
            grade = grade + float(weights[j])*int(allgrades[j])

        print("Student #",i+1,': "%.2f"%grade, sep="")

    myFile.close()

main()
```

Note that since the lists store strings, we had to convert each list item to a float or int, respectively to properly carry out the desired calculation.
