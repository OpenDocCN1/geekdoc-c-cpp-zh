```
{cout << "Student Name and Grade" << endl;
char stname [10];
int grade, ct = 0, sum = 0;
while (inFile >> stname >> grade, !inFile.eof()))
{cout << stname << " " << grade << endl;
++ct; sum += grade;}
if (ct)
{cout << setw (7) << setprecision (4)
<< "Count of students is " << ct
<< " Total is " << sum
<< " Average is " << (double) sum/ct
<< endl);}
else
cout << "File was empty." << endl;
}
return EXIT_SUCCESS;
}
```

Running the program in Windows will produce the following output in the file created in the input program.

Student Name and Grade
Andrew 75
Kathy 93
Mary_Ann 86
Count of students is 3 Total is 254 Average is 84.67

# 10.3 Dynamically Providing an Input File Name

The technique which is illustrated in the two programs above has hard-coded the name stugrade.dat into those programs. This method is inflexible because that file name must always be associated with those two programs. Because the first program always creates a new copy of the file, any previous copy of the file will be destroyed when that program is run.

A more general way of handling the file nomenclature is to allow the file name to be entered dynamically into the programs at run time, as demonstrated below. This is