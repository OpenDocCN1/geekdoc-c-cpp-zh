For logfiles, people often want fixed-length file names. In such cases, we can pad the names with the appropriate number of leading zeros:

```
name << "myfile" << setw(6) << setfill('0') << seq_no << ".log"; // i.e., myfile000017.log
```

Yes, external constraints can make I/O messy.

Usually, we initialize an istream with a string and then read the characters from that string using input operations. Conversely, we typically initialize an ostringstream to the empty string and then fill it using output operations.

# Drill

+   [1] Start a program called Test_Output.cpp. Declare an integer birth_year and assign it the year you were born.

+   [2] Output your birth_year in decimal, hexadecimal, and octal form.

+   [3] Label each value with the name of the base used.

+   [4] Did you line up your output in columns using the tab character? If not, do it.

+   [5] Now output your age.

+   [6] Was there a problem? What happened? Fix your output to decimal.

+   [7] Go back to 2 and cause your output to show the base for each output.

+   [8] Try reading as octal, hexadecimal, etc.:
+   cin >> a >> oct >> b >> hex >> c >> d;
+   cout << a << "\t" << b << "\t" << c << "\t" << d << "\n";
+   Run this code with the input
+   1234 1234 1234 1234
+   Explain the results.

+   [9] Write some code to print the number 1234567.89 three times, first using defaultfloat, then fixed, then scientific forms. Which output form presents the user with the most accurate representation? Explain why?

+   [10] Make a simple table including last name, first name, telephone number, and email address for yourself and at least five of your friends. Use strings to hold all values, even for the phone numbers. Experiment with different field widths until you are satisfied that the table is well presented.

+   [11] Defining a data type Point that has two coordinate members x and y. Define << and >> for Point as discussed in §9.3.1.

+   [12] Using the code and discussion in §9.3.1, prompt the user to input seven (x,y) pairs. As the data is entered, store it in a vector<Point> called original_points.

+   [13] Print the data in original_points to see what it looks like.

+   [14] Open an ofstream and output each point to a file named mydata.txt. We suggest the .txt suffix to make it easier to look at the data with an ordinary text editor if you are using Windows.

+   [15] Open an ifstream for mydata.txt. Read the data from mydata.txt and store it in a new vector called processed_points.