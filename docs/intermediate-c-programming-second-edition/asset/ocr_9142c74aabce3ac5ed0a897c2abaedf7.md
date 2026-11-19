# Chapter 18

# Programming Problems Using Structure

# 18.1 Sort a Person Database

This program sorts a database of people. Each person is an object with two attributes: name and age. The program sorts the people by ages or by names. The database is a text file containing two columns: age and name. A few lines of the database are shown below:

```
43 Peter
87 Linda
57 Gregory
61 Larry
```

This is the header file of the Person structure and the PersonDatabase structure.

```
// CH18:sort/person.h
#ifndef PERSON_H
#define PERSON_H
typedef struct
{
    int age;
    char * name;
} Person;
typedef struct
{
    int number; // number of persons
    Person ** person; // array of pointers to Person objects
} PersonDatabase;
// read person database from a file
// person is an array of pointers to person objects
// The function returns the pointer of a database or NULL
// The function returns NULL if reading from the file fails
PersonDatabase * PersonRead(char * filename);
void Person_sortByName(PersonDatabase * perdb);
void Person_sortByAge(PersonDatabase * perdb);
// save the database in a file.
// return 0 if fail, return 1 if succeed
int Person_write(char * filename, PersonDatabase * perdb);
// write to computer screen
void Person_print(PersonDatabase * perdb);
// release the memory of the database
```