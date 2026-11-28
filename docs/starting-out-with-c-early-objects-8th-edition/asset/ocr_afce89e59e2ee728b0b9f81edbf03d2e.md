# Program 13-22 (continued)

```
51 outputFile.writeInColor(blueInput, "blue");
52 getline(blueFile, blueInput);
53 }
54 }
55 if (blackFile && !blueFile)
56 {
57 // Only blackInput is good
58 outputFile.writeInColor(blackInput, "black");
59 getline(blackFile, blackInput);
60 }
61 if (blueFile && !blackFile)
62 {
63 // Only blueInput is good
64 outputFile.writeInColor(blueInput, "blue");
65 getline(blueFile, blueInput);
66 }
67 }
68 return 0;
69 }
70 //**********************************************************************
71 // Opens a specified file for reading or writing. The descr argument *
72 // is used in prompting for the name of the file.
73 //**********************************************************************
74 void openFile(fstream &file, string descr)
75 {
76 string fileName;
77 cout << "Enter the name of the " << descr << " file: ";
78 cin >> fileName;
79
80 // Determine whether the file should be opened for reading
81 // or writing based on the description (descr)
82 if (descr == "output")
83 file.open(fileName.data(), ios::out);
84 else
85 file.open(fileName.data(), ios::in);
86
87 // Check if file open was successful
88 if (!file)
89 {
90 cout << "Cannot open the file " << fileName;
91 exit(1);
92 }
93 }
```

# Sample Program Interaction with User Input Shown in Bold

Enter the name of the black file: blackfile.txt[Enter]
Enter the name of the blue file: bluefile.txt[Enter]
Enter the name of the output file: mergedfile.html[Enter]

The contents of the output file can be viewed in a browser.