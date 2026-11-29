![](bbox=[0.263, 0.106, 0.725, 0.335])

![](bbox=[0.222, 0.375, 0.513, 0.592])

![](bbox=[0.563, 0.425, 0.781, 0.592])

# Fig. 17.6 | Reading a sequential-access file. (Part 4 of 4.)

# Method openButton_Click

When the user clicks Open File, the program calls event handler openButton_Click (lines 21–66). Line 27 creates an OpenFileDialog, and line 29 calls its ShowDialog method to display the Open dialog (see the second screenshot in Fig. 17.6). The behavior and GUI for the Save and Open dialog types are identical, except that Save is replaced by Open. If the user selects a valid filename, lines 49–50 create a FileStream object and assign it to reference input. We pass constant FileMode.Open as the second argument to the FileStream constructor to indicate that the FileStream should open the file if it exists or throw a FileNotFoundException if it does not. (In this example, the FileStream constructor will not throw a FileNotFoundException, because the openFileDialog is configured to check that the file exists.) In the last example (Fig. 17.4), we wrote text to the file using a FileStream object with write-only access. In this example (Fig. 17.6), we specify read-only access to the file by passing constant FileAccess.Read as the third argument to the FileStream constructor. This FileStream object is used to create a StreamReader object in line 53. The FileStream object specifies the file from which the StreamReader object will read text.