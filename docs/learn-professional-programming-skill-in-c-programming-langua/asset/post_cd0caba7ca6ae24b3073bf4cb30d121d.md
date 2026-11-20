

| Function | Description |
| :--- | :--- |
| random | This function takes one argument maximum_limit as an integer that specifies the maximum limit of the random numbers. When we give any integer value to the maximum_limit argument then this function will generate random numbers from 0 to the maximum_limit minus one. For example, if the value of this argument is 100 then the random function will generate random numbers between 0 and 100, if the value of this argument is 150 then this function will generate random numbers between 0 and 150 etc. The following program # 22 demonstrates this function in details. |
| rand | This function is used to generate random numbers between 0 and n-1. Following is the general declaration of this function: int rand(void); The maximum_limit is an integer value that specifies the maximum limit of the random numbers we want to generate. |
| lsearch | This function is used to perform a linear search. |
| system | This function is used to execute the MS DOS commands. When MS DOS command is successfully executed then this function return 0 otherwise it returns -1. Following is the general declaration of this function: int system(const char *command); This function takes one argument *command that specifies the MS DOS command as a string. When we want to execute a MS DOS command then we give MS DOS command to the argument of this function as a string. |

| Function | Description |
| :--- | :--- |
| exit | This function is used to terminate the calling process or the current running program. Following is the general declaration of this function: void exit(int status); This function takes an integer argument status that specifies the status of the process or the current running program. If the value of the argument status is 0 then the program will be terminated normally, otherwise if the value of the argument status is 1 then the program will be terminated abnormally. |
| _cexit | This function is used to stop the current process or execution of the current running program without termination. Following is the general declaration of this function: void _cexit(void); |

## Program # 22

Write a program that produces 10 random numbers between 0 and 100.

### Program

| First method | Second method |
| :--- | :--- |
| #include<stdio.h>
#include<iostream.h>
void main(void)
{
int i;
randomize();
for(i = 1; i <= 10; i++)
cout<<random(100)<<"\n";
} | #include<stdio.h>
#include<iostream.h>
void main(void)
{
int i;
randomize();
for(i = 1; i <= 10; i++)
cout<<rand() % 100<<"\n";
} |

## DOS.H

This header file contains various functions for different purposes and operations such as Interrupts handling functions, the Date and Time handling functions, the Disk Management functions, the Terminates and Stay Resident (TSR) functions that are used to develop TSR applications, and the Sound producing functions. Following is the details of these functions:

| Function | Description |
| :--- | :--- |
| absread | This function will be covered in Chapter # 12. |
| abswrite | This function will be covered in Chapter # 12. |
| getdfree | This function will be covered in Chapter # 12. |
| _dos_getdiskfree | This function will be covered in Chapter # 12. |
| getfat | This function will be covered in Chapter # 12. |
| getfatd | This function will be covered in Chapter # 12. |
| disable | It is a macro which is used to disable the hardware interrupt. |
| allocmem | This function will be covered in Chapter # 10. |
| freemem | This function will be covered in Chapter # 10. |
| delay | This function is used to slowdown the execution time of a program or suspends the execution of a program up to a specified time interval. When we run a program then usually the program is executed very fast and we cannot see the step by step execution process of a program or a block of codes. If we want to see the step by step execution of a program or a block of codes then we use the delay() function to slowdown the execution process of a program or a block of codes. For example, in a program if we use a loop that prints ten integer numbers from 1 to 10 and when we run that program then it prints ten integer numbers very fast and we cannot see the execution process of the loop. If we want to see the step by step execution process of the loop then we use the delay() function to slowdown the execution process of the loop. The delay() function takes a time interval as an argument and slowdown the execution of the program or a block of codes. Following is the general declaration of this function: void delay(unsigned milliseconds); This function takes one argument millisecond that specifies the time interval in milliseconds. The program # 23 demonstrates this function in details. |

## gettime

This function is used to get the system time. Following is the general declaration of this function:

```
void gettime(struct time *time_pointer);
```

This function takes one argument *time_pointer that specifies the built-in structure time. The built-in structure time is declared in the DOS.H header file. Following is the declaration of the time structure:

```
struct time
{
    unsigned char ti_min;   //for minutes
    unsigned char ti_hour;  //for hours
    unsigned char ti_sec;   //for seconds
    unsigned char ti_hund;  //for hundredths
};
```

When we want to get the system time then we declare a structure variable from the built-in structure time and give to the gettime function as an argument.

| Function | Description |
| :--- | :--- |
| settime | This function is used to set the system time. Following is the general declaration of this function: void settime(struct time *time_pointer); This function takes one argument *time_pointer that specifies a built-in structure time. The program # 24 demonstrates this function in detail. |
| getdate | This function is used to get the system date. Following is the general declaration of this function: void getdate(struct date *date_pointer); This function takes one argument *date_pointer that specifies the built-in structure date. The built-in structure date is declared in the DOS.H header file. Following is the declaration of the date structure: struct date { int da_year; //for year char da_day; //for day char da_mon; //for month }; When we want to get the system date then we declare a structure variable from the date structure and give to the getdate function as an argument. |
| setdate | This function is used to set the system date. Following is the general declaration of this function: void setdate(struct date *date_pointer); This function takes one argument *date_pointer that specifies the built-in structure date. The program # 25 demonstrates this function in details. |

| Function | Description |
| :--- | :--- |
| sound | This function is used to produce sound. It usually turns on the pc speaker at a specified frequency. This function takes one argument that specifies the sound frequency level. When we want to produce a sound then we give a specified frequency level of sound to the argument of this function. The frequency level specifies frequency of the sound in hertz. The hertz is the SI unit of frequency and it can be define as cycles per second. This function produces a sound according to the frequency level of sound we provided to the argument of this function. Following is the general declaration of this function: void sound(unsigned frequency); This function takes an unsigned numeric argument frequency that specifies the sound frequency level in hertz. The different frequencies produce different sound. |
| nosound | This function is used with the conjunction of the sound() function to turn off the produced sound of the sound() function. When sound() function produced sound with any frequency level then it cannot terminate that sound automatically and it produces that sound continuously until we use the nosound() function. Each sound() function requires a nosound() function to terminate the produced sound of the sound() function. Following is the general declaration of this function: void nosound(void); |
| geninterrupt | This function will be covered in Chapter # 12. |
| int86 | This function will be covered in Chapter # 12. |
| int86x | This function will be covered in Chapter # 12. |
| intdos | This function will be covered in Chapter # 12. |
| segread | This function will be covered in Chapter # 12. |
| keep | This function will be covered in Chapter # 12. |

