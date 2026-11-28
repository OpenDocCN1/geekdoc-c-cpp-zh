The ReadLine method call in line 21 reads an item from the file’s current read position and assigns that value to the studentName variable. Once this statement executes, the studentName variable is assigned the string “Kathryn Stevens”. The file’s read position is advanced to the next item, as shown in Figure 5-33.

# Figure 5-33 Read position after the third ReadLine method call

![](bbox=[0.25, 0.19, 0.88, 0.25])

The last ReadLine method call appears in line 25. It reads an item from the file’s current read position and assigns that value to the studentName variable. Once this statement executes, the studentName variable is assigned the string “Carly Colombo”. The file’s read position is advanced to the end of the file, as shown in Figure 5-34.

# Figure 5-34 Read position after the fourth ReadLine method call

![](bbox=[0.25, 0.38, 0.88, 0.44])

> NOTE: Did you notice that the previous code sample read the items in the Students.txt file in sequence, from the beginning of the file to the end of the file? Recall from our discussion at the beginning of the section that this is the nature of a sequential access file.

# Reading Numeric Data from a Text File

Remember that when data is stored in a text file, it is encoded as text, using a scheme such as Unicode. Even if the file contains numbers, those numbers are stored in the file as a series of characters. Furthermore, when you read an item from a text file with the StreamReader class’s ReadLine method, that item is returned as a string.

Suppose a text file contains numeric data, such as that shown in Figure 5-35. When we use the ReadLine method to read the items from the file, we get the strings “10”, “20”, and “30”. If we need to perform math with these values, we must convert each value from a string to a numeric data type. We can use the Parse or TryParse families of methods that you already know about to perform this conversion.

# Figure 5-35 A text file containing numeric data

![](bbox=[0.4, 0.78, 0.73, 0.93])