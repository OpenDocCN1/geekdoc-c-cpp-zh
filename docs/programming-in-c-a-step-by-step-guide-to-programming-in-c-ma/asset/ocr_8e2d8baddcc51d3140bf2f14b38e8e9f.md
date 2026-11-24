```
tot[j]=t;
}
}
}
printf("\\nRollno.\\tName\\tTotal marks in decreasing order of total marks is:\\n");
for(i=0;i<n;i++)
{
printf("%d\\t",s[i].rollno);
printf("%s\\t",s[i].name);
printf("%d\\t",s[i].tot);
}
getch();
}
```

# Self Assessment Questions

9.We can use structures to describe the format of a number of related variables. (True/False)
10.You can declare an array of structures where each element is defined to be of the type _______.

# 10.5 Pointers to Structures

Pass by value may be very inefficient if the structure is large (i.e., has many members). They have identical declaration syntax and member access, but they serve a very different purpose. Defining pointer types is the same as for variables