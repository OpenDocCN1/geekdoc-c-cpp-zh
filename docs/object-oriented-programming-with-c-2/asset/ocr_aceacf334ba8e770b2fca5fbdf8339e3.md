```
fin.close();
/* sorting begins */
for(i = 0; i < nor; i++)
for(j = i + 1; j < nor; j++)
if (ep[i].salary > ep[j].salary)
{
t = ep[i];
ep[i] = ep[j];
ep[j] = t;
}
/* sorting ends */
fout.open("emps.dat");
for(i = 0; i < nor; i++)
fout.write((char*)sep[i], sizeof(ep[i]));
fout.close();
cout << "\n Sorted List of Employees in the increasing order of salary \n";
fin.open("emps.dat");
show_recs(fin);
return 0;
}
```

```
int no_of_recs(ifstream& fin)
{
int last_byte, nor;
fin.seekg(0, ios::end);
last_byte = fin.tellg();
nor = last_byte / sizeof(emp);
return nor;
}
```

```
void show_recs(ifstream& fin)
{
emp e;
while(fin.read((char*)&e, sizeof(e)))
e.display();
fin.clear();
}
```