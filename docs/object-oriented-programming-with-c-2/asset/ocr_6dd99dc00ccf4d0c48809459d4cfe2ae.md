```
int main(void)
{
fstream empfile("emp.dat", ios::in | ios::app | ios::binary);
emp e;
int n, i;
cout << "Enter the number of employees to be appended\n";
cin >> n;
cout << "Enter" << n << "Employees details \n";
for(i = 1; i <= n; i++)
{
e.get();
empfile.write((char*) &e, sizeof(e));
}
empfile.seekg(0);
cout << "Contents of empfile after appending \n";
empfile.read((char*) &e, sizeof(e));
while(!empfile.eof())
{
e.display();
empfile.read((char*) &e, sizeof(e));
}
empfile.close();
return 0;
}
```

# Input-Output:

Enter the number of employees to be appended
1
Enter 1 Employees details
Enter empno, name and salary
124 Dev 4509
Contents of empfile after appending
121 Nishu 2300
122 Harsha 4500
124 Dev 4509

# Explanation

In Program 18.6, the file emp.dat is opened with the statement fstream empfile("emp.dat", ios::in|ios::app| ios::binary ). Note that empfile is an object of type fstream and the file is opened in both input and append mode. The mode ios::app enables us to append new records to the file by positioning the put pointer of the stream at the end of the file. The number of employees to be appended is accepted into the variable n. The segment of code responsible for accepting n employees' details and writing them onto the file is: