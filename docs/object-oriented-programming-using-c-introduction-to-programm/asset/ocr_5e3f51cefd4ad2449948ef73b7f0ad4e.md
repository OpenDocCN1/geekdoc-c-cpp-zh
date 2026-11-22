# CHAPTER THIRTEEN

```
int main()
{
    string name;
    int count;
    const char * FILENAME = "MyFriends.txt";
    ofstream writingFile(FILENAME);
    ifstream readingFile;
}
```

> Instead of storing the data file in the default folder in your program, you might prefer to use a full path as the file name, for example:
> const char * FILENAME = "c:\\temp\\MyFriends.txt";

+   3. Test whether the output file was opened successfully; if not, display a message. The rest of the program statements execute in the else clause, that is, only if the file was opened successfully. Otherwise, prompt the user for the name of a friend and, while the user does not indicate end-of-file, write the name to the output file and prompt for a new name.
+   
+   ```cpp
+   if(!writingFile.good())
+       cout << "File could not be opened for writing" <<
+            endl;
+   else
+   {
+       cout << "Enter a name or end-of-file to quit ";
+       while(cin >> name)
+       {
+           writingFile << name << endl;
+           cout << "Enter a name or end-of-file to quit ";
+       }
+   }
+   ```

+   4. Close the output file and then open it for input. Set the count to 0.
+   
+   ```cpp
+   writingFile.close();
+   readingFile.open(FILENAME);
+   count = 0;
+   ```

+   5. Test whether the file was opened successfully and issue a message if it was not. Otherwise, read the names in a loop. Add 1 to the count variable each time a record is read, and display the count and the name. At the end of the list of names, display the final count. After the closing brace for the if statement, add the return statement and the closing brace for the program.