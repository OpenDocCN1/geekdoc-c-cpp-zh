```
Program 5-23 (continued)

int main()
{
   ifstream inputFile;
   string filename;
   int number;

   // Get the filename from the user
   cout << "Enter the filename: ";
   cin >> filename;

   // Open the input file
   inputFile.open(filename.c_str());

   // If the file successfully opened, process it
   if (inputFile)
   {
      // Read the numbers from the file and display them
      while (inputFile >> number)
         cout << number << endl;

      // Close the file.
      inputFile.close();
   }
   else
   {
      // Display an error message
      cout << "Error opening the file.\n";
   }

   return 0;
}
```

**Program Output with Example Input Shown in Bold**
Enter the filename: **myData.txt**[Enter]
100
125
150
150
200

+   **Checkpoint**
+   5.23 A) What is an output file? B) What is an input file?
+   5.24 What header file must be included in a program to use files?
+   5.25 What five steps must be taken when a file is used by a program?
+   5.26 What is the difference between a text file and a binary file?
+   5.27 What is the difference between sequential access and random access?
+   5.28 What type of file stream object do you create if you want to write data to a file?
+   5.29 What type of file stream object do you create if you want to read data from a file?