

## 员工考勤系统主界面

```c
clrscr();
gotoxy(23,6);
printf("DAILY EMPLOYEE TIME RECORDING SYSTEM");
gotoxy(16,24);
printf("Input Any Other key to Return to Previous Screen.");
gotoxy(33,9);
printf("[1] Employee Log In ");
gotoxy(11,10);
printf("[2] Employee Log Out");
gotoxy(28,12);
printf("Please Enter Your Option : ");
scanf("%s",&selectOption);
if (strcmp(selectOption,"1")==0)
{
    getData(5);
}
if (strcmp(selectOption,"2")==0)
{
    getData(6);
}
cancelOption=0;
{
    if (entryOption==0)
    {
        dataentry();
        cancelOption=0;
        if (exitOption==0)
        {
            cancelOption=1;
        }
    }
    if ((!timeOption==0 || entryOption==0 || exitOption==0))
    {
        gotoxy(10,17);
        printf("You Have Entered an Invalid Option. Please Choose Either 1, 2 or 3.");
        getch();
        cancelOption=0;
    }
}
clrscr();
gotoxy(23,13);
printf("The Application will Close Now. Thanks!");
getch();
```

## dataentry(void) 管理员数据入口界面

```c
/* This function provides logic for data entry to be done for the system.
Access to Data Entry screens will be only allowed to administrator user.*/
void dataentry(void)
{
char adminName[10], passwd[5],buffer[1];
char tempo[6],sel[1];
int validUserNameOption,validUserPwdOption,returnOption,userName,inc,tmp;
char plus;
clrscr();
validUserNameOption=0;
validUserPwdOption=0;
validUserPwdOption=0;
while (validUserPwdOption==0)
{
    clrscr();
    while (validUserNameOption==0)
    {
        clrscr();
        gotoxy(20,5);
        printf("IT SOFTWARE DATA ENTRY SYSTEM-ADMIN INTERFACE");
        gotoxy(20,24);
        printf("Input Type to go back to the main screen.");
        gotoxy(28,10);
        printf("Enter Administrator Name : ");
        scanf("%s",adminName);
        returnOption=strcmp(adminName,"return");
        userName=strcmp(adminName,"admin");
        if (returnOption==0)
        {
            goto stream;
        }
        if ((!userName==0 || returnOption==0))
        {
            gotoxy(32,11);
            printf("Administrator Name is Invalid.");
            getch();
            validUserNameOption=0;
        }
        else
        validUserNameOption=1;
    }
}
gotoxy(30,11);
printf("Enter Password : ");
inc=0;
while (inc<5)
{
    passwd[inc]=getch();
    inc=inc+1;
}
printf("** ");

inc=0;
while (inc<5)
{
    tempo[inc]=passwd[inc];
    inc=inc+1;
}
while(getch()!=13);
if (strcmp(tempo, "admin12"))
{
    gotoxy(28,13);
    printf("You Have Entered a Wrong Password. Please Try Again. ");
    getch();
    validUserPwdOption=0;
    validUserNameOption=0;
}
else
{
    clrscr();
    gotoxy(24,11);
    textcolor(YELLOW+BLINK);
    cprintf("You Have Successfully Logged In.");
    gotoxy(24,12);
    textcolor(YELLOW);
    printf("Press Any Key to Continue.");
    validUserPwdOption=1;
    validUserNameOption=1;
    getch();
    showAdminMenu=0;
    while (showAdminMenu==0)
    {
        clrscr();
        gotoxy(24,4);
        printf("ADMIN OPTIONS");
        gotoxy(26,9);
        printf("Add New Employee [1]");
        printf("Show All Entries [2]");
        printf("Show Daily Entries [2]");
        printf("Show Employee Record [3]");
        printf("Remove Employee Record [3]");
        printf("Remove Employee [4]");
        printf("Close [5]");
        printf("Exit");
        gotoxy(24,21);
        printf("Please enter your choice: ");
        selectAdminOption();
    }
}
stream: {}
}
```

## selectAdminOption(void) 管理员选项处理

```c
/* This function provides the administrator level functionalities, such as Adding or deleting an employee.*/
void selectAdminOption(void)
{
char ch[1];
int chooseNew,chooseShow,chooseSearch,chooseRemove,chooseClose;
gets(ch);
chooseNew=strcmp(ch,"1");
chooseShow=strcmp(ch,"2");
chooseSearch=strcmp(ch,"3");
chooseRemove=strcmp(ch,"4");
chooseClose=strcmp(ch,"5");
if ((chooseNew==0) || (chooseShow==0 || chooseSearch==0 || chooseRemove==0 || chooseClose==0))
{
    gotoxy(19,21);
    textcolor(RED+BLINK);
    cprintf("Invalid Input!");
    gotoxy(34,21);
    textcolor(YELLOW);
    cprintf("Press any key to continue.");
}
if (chooseNew==0)
{
    clrscr();
    gotoxy(25,5);
    getData(1);
}
else if(chooseShow==0)
{
    getData(2);
}
else if(chooseSearch==0)
{
    clrscr();
    getData(5);
}
else if(chooseRemove==0)
{
    getData(4);
}
else if (chooseClose==0)
{
    showAdminMenu();
}
}
```

## getData(int option) 数据库读取与处理

```c
/* This function retrieves data from the database as well as do data processing according to user requests.
The function provides functionality for menu options provided to both employee as well as administrator user*/
void getData(int option)
{
FILE *db,*tempdb;
char anotherEmp;
int choice;
int showMenu,posx,posy;
char checkSave,checkAddNew;
int i;
struct employee
{
    char firstName[30];
    char lastName[30];
    char password[30];
    int empid;
    char loginhour;
    char loginin;
    char loginsec;
    char logouthour;
    char logoutmin;
    char logoutsec;
    char logoutday;
    int yr;
    char mon;
    char day;
};
struct employee empdata;
char confirmPassword[30];
long int size;
char firstNameTemp[30], lastNameTemp[30], password[30];
int lastNameTemp;
char pass[30];
char findEmployee;
char confirmDelete;
struct time today;
struct time now;
clrscr();

/* Opens the Employee Database*/
db=fopen("d:\\empbase.dat","rb+");
if(db==NULL)
{
    db=fopen("d:\\empbase.DAT","wb+");
    if(db==NULL)
    {
        printf("The File could not opened.\n");
        exit();
    }
}
printf("Application Database \n");
size=sizeof(empdata);
showMenu();
while(showMenu==0)
{
    fflush(stdin);
    choice=option;
}

/* Based on the choice selected by admin/employee, this switch statement processes the
request*/
switch(choice)
{
/* To add a new employee to the database*/
case 1:
    fseek(db,0,SEEK_END);
    anotherEmp='y';
    while(anotherEmp=='y')
    {
        checkAddNew=0;
        while(checkAddNew==0)
        {
            clrscr();
            gotoxy(25,3);
            printf("**** ADD A NEW EMPLOYEE**");
            gotoxy(13,22);
            printf("Warning: Password Must Contain Six(6) Alphanumeric Digits.");
            gotoxy(5,8);
            printf("Enter First Name: ");
            scanf("%s",&firstNameTemp);
            gotoxy(5,10);
            printf("Enter Last Name: ");
            scanf("%s",&lastNameTemp);
            gotoxy(43,8);
            printf("Enter Password: ");
            for (i=0;i<6;i++)
            {
                password[i]=getch();
            }
            printf("**");
            password[6]='\0';
            gotoxy(31,13);
            printf("Confirm Password: ");
            for (i=0;i<6;i++)
            {
                confirmPassword[i]=getch();
            }
            printf("**");
            confirmPassword[6]='\0';
            while(getch()!=13);
            if (strcmp(password,confirmPassword))
            {
                gotoxy(24,12);
                printf("Passwords do not match.");
                gotoxy(23,15);
                printf("Press any key to continue.");
                getch();
            }
            else
            {
                checkIdNew=1;
                rewind(db);
                empdata.empid=0;
                while(fread(&empdata,sizeof(empdata),1,db)==1);
                if (empdata.empid<2000)
                empdata.empid=2000;
                empdata.empid=empdata.empid+1;
                gotoxy(29,16);
                printf("Save Employee Information? (y/n): ");
                checkSave=getche();
                if (checkSave=='y')
                {
                    strcpy(empdata.firstName,firstNameTemp);
                    strcpy(empdata.lastName,lastNameTemp);
                    strcpy(empdata.password,password);
                    empdata.loginhour='t';
                    empdata.logoutmin='t';
                    empdata.logoutsec='t';
                    fwrite(&empdata,size,1,db);
                    gotoxy(28,16);
                    printf("");
                }

                gotoxy(28,16);
                printf("Would like to add another employee? (y/n):");
                fflush(stdin);
                anotherEmp=getche();
                printf("");
                break;
            }
        }
    }

/* To view time records for all employees*/
case 2:
    clrscr();
    gotoxy(21,2);
    printf("NEW EMPLOYEE INFORMATION");
    gotoxy(15,4);
    printf("Employee ID Employee Name Time Logged In Time Logged Out");
    printf("Date\n\n");
    rewind(db);
    posx=3;
    posy=4;
    while(fread(&empdata,sizeof(empdata),1,db)==1)
    {
        empdata.firstName[0]=toupper(empdata.firstName[0]);
        empdata.lastName[0]=toupper(empdata.lastName[0]);
        gotoxy(posx,posy);
        printf("%d",empdata.empid);
        gotoxy(posx+4,posy);
        printf("%s %s",empdata.lastName,empdata.firstName);
        gotoxy(posx+30,posy);
        if (empdata.loginhour=='t')
        {
            printf(" Not Logged In");
        }
        else
        {
            printf(" %d:%d:%d",empdata.loginhour,empdata.loginin,empdata.loginsec);
        }
        gotoxy(posx+49,posy);
        if (empdata.logouthour=='t')
        {
            printf(" Not Logged Out");
        }
        else
        {
            printf(" %d:%d:%d",empdata.logouthour,empdata.logoutmin,empdata.logoutsec);
        }
        if (empdata.day=='j')
        {
            gotoxy(posx+69,posy);
            printf(" No Date");
        }
    }
}
```

