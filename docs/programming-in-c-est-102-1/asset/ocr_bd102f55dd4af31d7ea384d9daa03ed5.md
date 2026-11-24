```
} dob;
};
void display(struct Student st);
int main()
{
struct Student s;
printf("\nEnter Student record.\n");
printf("\nStudent name:\t");
scanf("%s", s.name);
printf("\nEnter Student roll no:\t");
scanf("%d", &s.roll);
printf("\nEnter Student DOB date:\t");
scanf("%d", &s.dob.date);
printf("\nEnter Student DOB month:\t");
scanf("%d", &s.dob.month);
printf("\nEnter Student DOB year:\t");
scanf("%d", &s.dob.year);
display(s);
return 0;
}
```

```
//Function to be called
```

```
void display(struct Student stu)
{
printf("\nStudent name is %s\n", stu.name);
printf("\nRoll number of %s is %d \n",stu.name,stu.roll);
printf("\nDate of Birth of %s is %d-%d-%d \n",stu.name,stu.dob.date,stu.dob.month,stu.dob.year);
}
```

# OUTPUT

Enter Student record:
Student name: Sam
Enter Student roll no: 10
Enter Student DOB date: 05
Enter Student DOB month: 07