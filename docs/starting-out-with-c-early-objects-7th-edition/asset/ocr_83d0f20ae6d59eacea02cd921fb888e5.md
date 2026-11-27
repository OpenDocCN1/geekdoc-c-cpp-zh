```
int main()
{
    char ch = toupper(ch);
    switch (ch)
    {
        case 'A':
            return 0;
    }
}
// Exercise (Incorrect Function call using uppercase and lowercase)
char name[20] = "AbrahamLincoln";
strcpy(name, "Alan");
return 0;
}
// Exercise (Incorrect using uppercase and lowercase)
char name[20] = "John";
char name[10];
strcpy(name, "Smith");
return 0;
}
```

# *Find the Errors*

29. Each of the following programs or program segments has errors. Find as many as you can.

```
A) char string[] = "100%";
   if (strcmp(string = "100%") == 0)
       exit(0);
```

```
B) char name[5];
   cin >> name;
   numeric = atoi(name);
```

```
C) char string1[] = "Billy";
   char string2[] = "Bob";
   strcmp(string1, string2);
```

```
D) char a = 'a', y = 'y';
   if (toupper(x) == y)
       exit(0);
```

# Soft Skills

30. You are a member of a standardisation committee for a new C++ standard, and there is a proposal on the table to drop C-strings from the language and support only strings from the language and support only C-