Lines 21 and 22: The statement in line 21 reads the next line of text from the file and assigns it to the studentName variable. After this line executes, the studentName variable is assigned the string "Kathryn Stevens". The statement in line 22 displays the contents of the studentName variable in a message box.

Lines 25 and 26: The statement in line 25 reads the next line of text from the file and assigns it to the studentName variable. After this line executes, the studentName variable is assigned the string "Carly Colombo". The statement in line 26 displays the contents of the studentName variable in a message box.

Line 29: This statement closes the Students.txt file.

# The Read Position

When a program works with an input file, a special value known as a read position is internally maintained for that file. A file's read position marks the location of the next item that will be read from the file. When an input file is opened, its read position is initially set to the first item in the file. As items are read from the file, the read position moves forward, toward the end of the file. Let's see how this works in the previous code sample (from the Student Names project). After the statement in line 10 executes, the read position for the Students.txt file is positioned as shown in Figure 5-30.

# Figure 5-30 The initial read position

![](bbox=[0.25, 0.45, 0.85, 0.5])

The ReadLine method call in line 13 reads an item from the file's current read position and assigns that item to the studentName variable. Once this statement executes, the studentName variable is assigned the string "Joe Morrell". In addition, the file's read position is advanced to the next item in the file, as shown in Figure 5-31.

# Figure 5-31 Read position after the first ReadLine method call

![](bbox=[0.25, 0.66, 0.85, 0.7])

The ReadLine method call in line 17 reads an item from the file's current read position and assigns that value to the studentName variable. Once this statement executes, the studentName variable is assigned the string "Chris Rich". The file's read position is advanced to the next item, as shown in Figure 5-32.

# Figure 5-32 Read position after the second ReadLine method call

![](bbox=[0.25, 0.87, 0.85, 0.91])