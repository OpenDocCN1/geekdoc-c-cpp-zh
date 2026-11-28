```
Program 13-13 (continued)

19     Info person; // Store person information
20     char response; // User response
21
22     // Create file object and open file for binary reading
23     fstream people("people.dat", ios::in | ios::binary);
24     if (!people)
25     {
26         cout << "Error opening file. Program aborting.\n";
27         return 0;
28     }
29
30     // Label the output
31     cout << "Here are the people in the file:\n\n";
32
33     // Read one structure at a time and echo to screen
34     people.read(reinterpret_cast<char *>(&person),
35                 sizeof (person));
36     while (!people.eof())
37     {
38         cout << "Name: ";
39         cout << person.name << endl;
40         cout << "Age: ";
41         cout << person.age << endl;
42         cout << "Address line 1: ";
43         cout << person.address1 << endl;
44         cout << "Address line 2: ";
45         cout << person.address2 << endl;
46         cout << "Phone: ";
47         cout << person.phone << endl;
48         cout << "\nStrike any key to see the next record.\n";
49         cin.get(response);
50         people.read(reinterpret_cast<char *>(&person),
51                     sizeof(person));
52     }
53     cout << "That's all the information in the file!\n";
54     people.close();
55     return 0;
56 }
```

```
Program Screen Output (Using the same file created by Program 13-12 as input)

Here are the people in the file:

Name: Charlie Baxter
Age: 42
Address line 1: 67 Kennedy Blvd.
Address line 2: Perth, SC 38754
Phone: (803)555-1234
(program output continues)
```