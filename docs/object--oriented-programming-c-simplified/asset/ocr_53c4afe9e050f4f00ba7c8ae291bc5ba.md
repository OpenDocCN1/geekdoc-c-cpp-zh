```
cout << "<Record does not found \n";
file.clear();
break;
case 4: cout << "<Enter the college roll number \n";
cin >> gm;
file.seekg(0, ios :: beg);
while(file.read((char*)&st,sizeof(st)))
{
if(st.getcrn() == gm)
{
cout << "<Record found \n";
found = 1;
st.show_data();
int ans;
cout << "<Are you sure to delete this
record (1/0) ?\n";
cin >> ans;
if(ans == 1)
{
file.seekg(0, ios :: beg);
fstream newfw;
newfw.open("newstu.txt", ios :: out);
while(file.read((char*)&st,sizeof(st)))
{
if(st.getcrn() != gm)
newfw.write((char*)&st,sizeof(st));
}
file.close();
remove("student.txt");
newfw.close();
rename("newstu.txt", "student.txt");
file.open("student", ios :: in | ios :: out | ios :: binary
| ios :: ate);
cout << "<Record deleted\n";
}
}
}
if(found == 0)
{
cout << "<Record does not found\n";
file.clear();
break;
}
```