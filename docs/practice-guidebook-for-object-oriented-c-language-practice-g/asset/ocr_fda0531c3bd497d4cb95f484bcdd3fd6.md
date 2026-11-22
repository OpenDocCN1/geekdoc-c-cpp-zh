```
}
void main()
{
int n[5]={10,20,30,40,50},i;
cout<<"nBefore calling, array contains\n"; for(i=0;i<5;i++)
cout<<" "<<n[i];
change(n,5);
cout<<"nAfter calling, array contains\n"; for(i=0;i<5;i++)
cout<<" "<<n[i];
}
```

# 16. Program to understand the concepts of passing structure variable as argument

```
// Program 1
#include <iostream.h> struct person
{
char name[30]; int age;
};
void printperson(struct person p) {
cout<<"nName = "<<<p.name; cout<<"nAge = "<<<p.age; }
void main()
{
struct person p1,p2;
cout<<"nEnter Person 1 Name and Age\n"; cin>>p1.name>>p1.age;
cout<<"nEnter Person 2 Name and Age\n"; cin>>p2.name>>p2.age;
printperson(p1);
printperson(p2);
}
```

```
// Program 2
#include <iostream.h> struct person
{
char name[30];
int age;
};
void printperson(struct person p)
{
cout<<"nName = "<<<p.name; cout<<"nAge = "<<<p.age;
}
void readperson(struct person &p)
{
cout<<"nEnter Person Name and Age\n"; cin>>p.name>>p.age;
}
void main()
{
```