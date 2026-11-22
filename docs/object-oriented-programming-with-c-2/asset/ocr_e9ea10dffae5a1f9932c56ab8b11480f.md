```
{
    flag = 1;
    break;
}
/* Searching for s in names ends */
if (flag)
    cout << sname << " is found \n ";
else
    cout << sname << " is not found \n ";
return 0;
}
```

# Input-Output:

Enter 5 Names
Raja
Gopal
Vishesh
Arjun
Nishanth

List of Names
Raja
Gopal
Vishesh
Arjun
Nishanth

Enter name to be searched
Vishesh
Vishesh is found

# Explanation

In Program 9.17, names is declared to be two-dimensional array of char type of size 5 * 20. Maximum 5 names can be stored in it and each name can have up to 20 characters including the null character '\0'. sname is declared to be one-dimensional array of char type. It can accommodate a single name with the maximum length of 19 characters. Five names are read into names. The name to be searched is read into sname. The following segment of the program is to search for sname in names:

```
flag = 0;
for( i = 0; i < 5; i++)
if (strcmp( names[i], sname) == 0)
{
    flag = 1;
    break;
}
```

The variable flag acts as a Boolean variable. Before searching for sname in names begins ( Before the for loop is entered), Flag is set to 0. The for loop is to select each name in names and try to match them