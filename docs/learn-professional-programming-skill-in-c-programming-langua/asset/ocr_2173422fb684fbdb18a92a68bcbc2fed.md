# Program # 17

Write a program that deletes a directory (folder) from the disk.

# Program

```
//include header files here
void main()
{
union REGS inregs, outregs;
char *dir_name;
inregs.h.ah = 58; //service number
cout<<"Enter directory name = ";
gets(dir_name);
inregs.x.dx = (unsigned int) dir_name;
intdos(&inregs, &outregs);
if(outregs.x.cflag == 0)
cout<<"Directory successfully deleted";
}
```

# Program # 18

Write a program that deletes a file from the disk.

# Program

```
//include header files here
void main()
{
union REGS inregs, outregs;
char *file_name;
inregs.h.ah = 65; //service number
cout<<"Enter file name with extension = ";
gets(file_name);
inregs.x.dx = (unsigned int) file_name;
intdos(&inregs, &outregs);
if(outregs.x.cflag == 0)
cout<<"File successfully deleted";
else
switch(outregs.x.ax)
{
case 2:
```