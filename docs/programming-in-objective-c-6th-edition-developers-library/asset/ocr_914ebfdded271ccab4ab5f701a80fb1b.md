```
for ( NSString *elem in dataArray2 )
    NSLog (@"%@%@", elem);
}
return 0;
}
```

# Program 19.11 Output

```
dataArray:
one
two
three
dataArray2:
oneONE
two
three
```

The output verifies that changing the first element of dataArray2 had no effect on the first element of dataArray. That's because a new copy of the string was made through the archiving/unarchiving process.

The copy operation in Program 19.11 is performed with the following two lines:

[Click here to view code image](#)

```
data = [NSKeyedArchiver archivedDataWithRootObject: dataArray];
dataArray2 = [NSKeyedUnarchiver unarchiveObjectWithData: data];
```

You can even avoid the intermediate assignment and perform the copy with a single statement, like this:

[Click here to view code image](#)

```
dataArray2 = [NSKeyedUnarchiver unarchiveObjectWithData:
    [NSKeyedArchiver archivedDataWithRootObject: dataArray]];
```

You might want to keep this technique in mind next time you need to make a deep copy of an object or of an object that doesn't support the NSCopying protocol.

# Exercises

+   1. In Chapter 6, “Making Decisions,” Program 6.10A generated a table of prime numbers. Modify that program to store the numbers inside an NSMutableArray object. Then write the resulting array as an XML property list to the file primes.pl. Examine the contents of the file.

+   2. Write a program to read in the XML property list created in Exercise 1 and store the values in an array object. Display all the elements of the array to verify that the restore operation was successful.

+   3. Modify Program 19.2 to display the contents of one of the XML property lists (.plist files) stored in the /Library/Preferences folder.

+   4. Write a program to read in an archived AddressBook and look up an entry based on a name