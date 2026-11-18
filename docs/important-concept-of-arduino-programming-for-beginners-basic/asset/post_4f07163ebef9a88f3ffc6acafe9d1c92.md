
today.m = 8;
today.y = 2019;

> "If we want to take value from the user then how to initialize the value."

We create another variable d1, if we want to assign today value to d1. Like we have placed value in today = {26, 8, 2019}. Now how to copy it to d1.

## 1. First Type

```
d1.d = today.d;
d1.m = today.m;
d1.y = today.y;
```

There is a simpler way
d1 = today;

Here d1 is also of the same type and today is also of the same type. Therefore it is possible to assign, this will bring all the information that is placed in today to d1.

- Now, understand how to take input from the user. We have to take the value from the user and place it in d1. First of all, we will give a message to the user("Enter today's date").

Then scanf("%d / %d / %d", &d1.d, &d1.m, &d1.y);
The user also has to separate the data by applying slash (/) while inputting the data.

```
struct date
{
int d, m, y;
};
```

```
void main()
{
struct date today, d1;
today.d = 26;
today.m = 8;
today.y = 2019;

d1 = today;
clrscr();
printf("Enter today's date");
scanf("%d / %d / %d", &d1.d, &d1.m, &d1.y);
printf("Date: %d / %d / %d", d1.d, d1.m, d1.y);
getch();
}
```

## Part-2

- All the variables in the array are of the same type. But all the variables in the structure can also be of different types and can be the same type.

- By creating a structure, we create a new data type.

“Now we will make a program in which we have to keep the information of a book. But the book is an information that has a collection of data. Like- ID number and title and price of the book. So to manage all these information, we will create a structure.”

“When we create a program, we first create a data type of book. Then inside it we will create many variables like book id, title, price.”

```
For book id – int bookid;
For book title – char title[20];
For book price – float price;
```

Now the variable created by the book data type will contain three values.

We created a main () function in which we create a variable of book type - b1. (struct book b1;)

Here b1 is a variable inside which there will be three things.( bookid, title, price).

![](img/4e2bd9c264a56d2f48e837cfc3e4ff7d_47_0.png)

First, b1 will get a place in the memory. And in his memory, bookid will get the first place. bookid is a member variable. Then the other member variable ie title will also get a place in the memory of b1. And then price member variable will also find a place in the memory of b1.

“Now we want to input the data from the user. So for this work we will use a function named input (), that is, we will call the input () function. This function will return us by inputting the value of the book, then this value we will assign in b1 (b1 = input(); )find which nature this function is because nothing has been written in its parentheses . This function is from Take Nothing Nature but it is assigning something in B1, then it is of take Something Nature. It is returning value in b1 variable, and type of b1 is book.

- Type of bookid – int
- Type of title – char
- Type of price – float

Similarly, the type of b1 is book. So we will have to return type of book also. ( struct book input() )

We will now write something inside this function, first we will create another function inside it. ( struct book b:)

Then we will message the user in printf ().

Then we will print the value from the user in scanf(). [scanf("%d",&b.bookid)]

use the (.) Operator to access member variables. And use the gets () function for strings. [gets(b.title);]

Then we used scanf () for float value. [scanf("%f", &b.price); ]

We have taken all these information from the user, all this information in b. Now we want to store all these information in b1. So we will return() the value of b, then value will be copied into B1.

we saw how to how to structure return a function.

```
struct book
{
int bookid;
char title[20];
float price;
};
```

```
struct book input()
{
struct book b;
printf("Enter bookid, title and price");
scanf ("%d", &b.bookid);
gets(b.title);
scanf("%f", &b.price);
return(b);
}
```

```
void main()
{
struct book b1;
b1 = input();
}
```

Now we create another function.[ display(b1);] In this function we have passed b1, so the nature of this function is takes something returns nothing. It is not doing anything return, so the returns are from Nothing Nature.

the argument is also passed in this function.

```
void display(struct book b)
```

We know that the value in b has arrived, now we will write printf() to print it. [ printf("\n %d %s %f", b.bookid, b.title, b.price);

This display function is also ready.

“scanf () does not take data from direct keyboard. The keyboard's data first goes to the input buffer. scanf () takes data from the input buffer. First, the scanf() goes into the buffer. If scanf() finds the empty buffer then it calls a function and then provide inputs the data from keyboard. If scanf() finds buffer full, he will not give permission to take new data from the keyboard. gets() work of is also to take data from the input buffer.

## Processing

“First of all scanf () is running, it get full buffer and when gets() is running then it get also buffer full. So in this way it is not able to take the fresh input data from the keyboard. So the data which is already placed in the buffer, went into the title of gets(). Then the price data went away in scanf().The solution to this problem is that when the get () runs, it should get the buffer empty. So for this, we have to write something before the gets() function.

- fflush(stdin);

It is an identifier, so it has to be included in the header file first. So for this we will write in the starting of the program. (#include <stdio.h>)

## Full Program

```
#include <stdio.h>
struct book
{
int bookid;
char title[20];
float price;
};
struct book input()
{
struct book b;
printf("Enter bookid, title and price");
scanf("%d", &b.bookid);
fflush(stdin);
gets(b.title);
scanf("%f", &b.price);
return(b);
}
void display(struct book b)
{
printf("\n %d %s %f", b.bookid, b.title, b.price);
}
void main()
{
struct book b1;
clrscr();
b1 = input();
display(b1);
getch();
}
```

## Arduino Programming

We hope that you have understood all the rules of C & C++ with complete honesty and dedication, when you have understood all these rules, then now you can understand Arduino programming easily. You must download the Arduino IDE software and prepare it to upload the program to the Arduino before working on the Arduino device. So first you have to download Arduino IDE. For this, you have to go to Google and type arduino.cc and as soon as you enter, the screen of the Google platform will open. You will see many options in this screen. But where you have to click where the software is written, then after two options will appear. One option will have ARDUINO CREATE and the other option will have DOWNLOADS (Download), so if you have to click on the download then after that many options will open but you have to download according to your window. So the option you have to download. As soon as you click on it, then the Arduino IDE will start downloading. And as soon as the file is downloaded, then you have to run that file by double clicking on it. Then in this way your Arduino IDE gets ready to do programming, now after that we will learn to do programming on it. Let us tell you the programming of Arduino is divided into three parts declaration statement, void setup (), void loop (). In these three parts, we do programming Arduino.

```
----
----
void setup() {
}
...
void loop() {
}
...
```

### Declaration Statement

- void setup()
- void loop()

### Declaration

In the declaration, we define those pins which we are going to use in our program. like-

```
int LED = 13;
int pir_pin = 7;
int value = 0;
const int ledPin = 13;
const int ldrPin = A0;
```

In this program we have written int LED = 13; So it is understood from int that we have created a variable of type int and named this variable LED and for this LED variable we have defined 13 number pins in Arduino.

### void setup():

In void setup () we tell whether the pins we are using in our program are input pin or output pins. And you have to use the pinMode () function to tell the input and output pins in your program, let us see how to write it.

```
pinMode(LED, OUTPUT); / pinMode(13, OUTPUT);
pinMode(pir_pin, INPUT);
pinMode(ldrPin,INPUT);
```

It is understood that the 13 number pin is the declare for LED. It is the output pin. pir_pin This is the input pin. And pin 7 on the Arduino board is designated for pir_pin. In this, we will write pinMode INPUT for the pin
