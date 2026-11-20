```
int marks;
};
int main()
{
//Allocate the memory space to a structure variable
struct student *std;
//Now store values in the structure student
std->name = "Asad";
std->marks = 89;
//Now display the values of structure
cout<<"Name = "<<std->name<<""
;
cout<<"Marks = "<<std->marks;
delete std; //Now release the allocated memory
getch();
return 0;
}
```