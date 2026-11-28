# Program 13-13 (continued)

```
// Read one structure at a time and echo to screen
people.read(reinterpret_cast<char *>(&person),
sizeof (person));
while (!people.eof())
{
    cout << "Name: ";
    cout << person.name << endl;
    cout << "Age: ";
    cout << person.age << endl;
    cout << "Address line 1: ";
    cout << person.address1 << endl;
    cout << "Address line 2: ";
    cout << person.address2 << endl;
    cout << "Phone: ";
    cout << person.phone << endl;
    cout << "\nStrike any key to see the next record.\n";
    cin.get(response);
    people.read(reinterpret_cast<char *>(&person),
sizeof(person));
}
cout << "That's all the information in the file!\n";
people.close();
return 0;
}
```

# Program Screen Output (Using the same file created by Program 13-12 as input)

Here are the people in the file:
Name: Charlie Baxter
Age: 42
Address line 1: 67 Kennedy Blvd.
Address line 2: Perth, SC 38754
Phone: (803)555-1234

Strike any key to see the next record.
Name: Merideth Murney
Age: 22
Address line 1: 487 Lindsay Lane
Address line 2: Hazelwood, NC 28737
Phone: (704)453-9999

Strike any key to see the next record.
That's all the information in the file!

> NOTE: Structures containing pointers cannot be correctly stored to disk using the techniques of this section. This is because if the structure is read into memory on a subsequent run of the program, it cannot be guaranteed that all program variables will be at the same memory locations. Because string class objects contain implicit pointers, they cannot be a part of a structure that has to be stored.