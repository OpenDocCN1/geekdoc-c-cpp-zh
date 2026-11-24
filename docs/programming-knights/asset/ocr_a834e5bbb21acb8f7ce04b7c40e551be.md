It's important to note that this ONLY works if the file from which you are reading is in the same directory as your python program. If it is not, then you have to provide the entire path to the file inside of the double quotes as well.

Once the file is open, Python provides us two ways in which we can read in the contents of the file. The first method, which will probably be used a majority of the time, is to read in the file, one line at a time. The method that reads in a single line is the readline method.

Let's say that the file numbers.txt has a single integer, n, on the first line, indicating the number of values appear in the file, subsequently. Then, following this line, we'll have n lines, with one number each. For now, let's assume our goal is simply to add all of the numbers in the file (except for the first one, which is indicating the number of numbers.)

The readline function returns a string storing the contents of the whole line. Thus, in order to truly read in the value on the first line of the file, we have to call two functions as follows:

```
numValues = int(myFile.readline())
```

Python knows WHERE to read from because we called the readline method on the file object, myFile, that we had previously initialized. This instructs Python to read an entire line from the designated file. Since this is the very first readline after the file was opened, it will read in the first line of the file. We then take that string and convert it to an integer using the int function. Then, this gets stored in the variable numValues.

A sample input file may contain the following contents:

+   5
+   27
+   16
+   22
+   25
+   14

Now that we know how to read in one integer on a line by itself, we can repeat this task appropriately to finish our program so that it sums up all the numbers in the file and prints this number to the screen:

```
def main():
    myFile = open("numbers.txt", "r")
    numValues = int(myFile.readline())

    sum = 0
    for i in range(numValues):
        num = int(myFile.readline())
        sum = sum + num
```