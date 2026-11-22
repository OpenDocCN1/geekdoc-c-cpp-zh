
} } Ans. The program will not compile because the array x is of type int but it also contains the element of double type.

## Q2. What will be the output of the following program?

```
public class Test2
{
    public static void main(String args[])
    {
        int x[][]={{3,9},{2,5},{4,4}};
        for(int k=0; k<x.length; k++)
        {
            for(int j=0; j<x.length-1; j++)
            {
                System.out.println(x[k][j]+2);
            }
        }
    }
}
```

Ans. The program will print

- 5
- 11
- 4
- 7
- 6
- 6

## Q3. What will be the output of the following program?

```
public class Test3
{
    public static void main (String args[])
    {
        char arr[] = { 'H','E','L','L','O'};
        char arr1[] = new char[10];
        System.arraycopy(arr, 1, arr1, 0, 2);
        System.out.print("Array after copy is: ");
        for(int y=0; y<arr1.length; y++)
        {
            System.out.print(arr1[y]);
        }
    }
}
```

Ans. The program will print:

Array after copy is: EL

## Q4. What will be the output of the following program?

```
class Test4 {
    public static void main(String args[])
    {
    String str="Hello";
    for(int x=20; x<str.length()+18; x++)
    {
    System.out.println(str + "java");
    }
    }
}
```

Ans. The program will print:
Hellojava
Hellojava
Hellojava

## Q5. What will be the output of the following program?

```
class Test5 {
public static void main(String args[])
{
String str[]={"Hi", "how", "are", "you"};
for(int x=0; x<str.length; x++)
{
System.out.println(str[x].length());
}
}
}
```

Ans. The program will not compile because the str.length() method used in the for loop is wrongly implemented. In for loop, the str.length() method is used to get the length of the string array, str, which is wrong. This is because, the length() method returns the length of a string while the length attribute returns the length of an array. Therefore, the str.length() method should be replaced with str.length to execute the program.

## Q6. What will be the output of the following program?

```
public class Test6 {
public static void main(String args[]) {
String str = "Excellent ";
for(int x=0; x<str.length; x++)
{
System.out.println(str);
}
}
}
```

Ans. The program will not compile because the str.length() method should be used to get the length of the string in place of str.length.

## Q7. What will be the output of the following program?

```
public class Test7{
public static void main(String args[]) {
String str=new String("Hello");
String str1=new String("Hello");
int x=5;
if(str.equals(str1))
{
    System.out.println("true 1");
}
if(str==x)
{
    System.out.println("true 2");
}
}
```

Ans. The program will not compile because the string value is compared with the int value.

## Q8. What will be the output of the following program?

```
class Test8
{
    public static void main(String args[])
    {
        System.out.println("Hello");
    }
}
```

Ans. Output of the preceding program is as follows:

Hello

## Programs

## Q1. Write a program to demonstrate octal representation of an integer number.

Ans. Program to demonstrate octal representation of an integer number is as follows:

```
class Program1 {
    public static void main(String args[]) {
    int five=05; // value of five is equal to decimal 5
    int eight=010; // value of eight is equal to decimal 8
    int ten=012; // value of ten is equal to decimal 10
    System.out.println("Octal value 012 is equivalent to "+ten+" in decimal");
    }
}
```

## Execution:

D:\code\chapter1>javac Program1.java
D:\code\chapter1>java Program1

## Output:

octal value 012 is equivalent to 10 in decimal

## Q2. Write a program to demonstrate hexadecimal representation of an integer number.

Ans. Program to demonstrate hexadecimal representation of an integer number is as follows:

```
class Program2
{
public static void main(String ar[]) {
int a=0X5; // value of a is equivalent to decimal 5
int b=0Xf; // value of b is equivalent to decimal 15
int c= 0Xd; // value of c is equivalent to decimal 13
System.out.println("Decimal five ="+a);
System.out.println("Decimal fifteen="+b);
System.out.println("Decimal thirteen="+c);
}
}
```

## Execution:

D:\code\chapter1>javac Program2.java
D:\code\chapter1>java Program2

## Output:

Decimal five= 5
Decimal fifteen= 15
Decimal thirteen=13

## Q3. Write a program to create an array to store 5 integer values. Also initialize the array with 5 random numbers and display the array elements in reverse order.

```
class Program3
{
public static void main(String args[])
{
int x[]={8,7,2,9,6};
int y=x.length;
for(int j=y-1; j>=0; j--)
{
System.out.print(x[j]);
}
}
}
```

## Execution:

D:\code\chapter3>javac Program3.java
D:\code\chapter3>java Program3

## Output:

69278

## Q4. Write a program to create an array to store 10 integer values. Also initialize the array with 10 random numbers, sort the array, and display the array elements.

```
class Program4
{
public static void main(String args[])
{
    int x[]={8,7,2,9,6,1,3,7,8,25,15};
    int temp;
    int y=x.length;
    for(int j=0; j<y; j++)
    {
        for(int m=1; m<(y-j); m++)
        {
            if(x[m-1]>x[m])
            {
                temp = x[m-1];
                x[m-1] = x[m];
                x[m] = temp;
            }
        }
    }
    for(int k=0; k<y;k++)
    {
        System.out.print(x[k] + " ");
    }
}
}
```

## Execution:

```
D:\code\chapter3>javac Program4.java
D:\code\chapter3>java Program4
```

## Output:

```
1 2 3 6 7 8 9 15 25 78
```

## Q5. Write a program to create an array to store 10 integer values. Also initialize the array with 10 random numbers and display all even values.

```
class Program5
{
    public static void main(String args[])
    {
        int x[]={2, 4, 5, 7, 9, 11, 48, 52, 69, 25};
        for(int j=0; j<x.length;j++)
        {
            if(x[j]%2==0)
            {
                System.out.print(x[j] + " ");
            }
        }
    }
}
```

## Execution:

```
D:\code\chapter3>javac Program5.java
D:\code\chapter3>java Program5
```

## Output:

2 4 48 52

## Q6. Write a program to create a character array to store 6 characters. Also initialize the array with 6 random characters. Now, create another array containing 10 characters. Copy the elements ranging from index 2 to 4 of first array to second array at the same index.

```
class Program6
{
    public static void main (String args[])
    {
        char first_arr[] = { 'k','d','e','m','m','k'};
        char second_arr[] = {'B','C','R','H','N','M','F','D','X','G'};
        System.out.print(" Elements in First array in between index 2 to 4 are ---");
        for(int x=2; x<=4; x++)
        {
            System.out.print(first_arr[x]);
        }
        System.out.print(" \n");
        System.out.print(" Elements in Second array in between index 2 to 4 are ---");
        for(int j=2; j<=4; j++)
        {
            System.out.print(second_arr[j]);
        }
        System.arraycopy(first_arr, 2, second_arr,2, 3);
        System.out.print(" \n");
        System.out.print("Elements in second array after coying are --- " );
        for(int y=2; y<=4; y++)
        {
            System.out.print(second_arr[y]);
        }
        System.out.print(" \n");
    }
}
```

## Execution:

D:\code\chapter3>javac Program6.java
D:\code\chapter3>java Program6

## Output:

Elements in first array in between index 2 to 4 are --- emm
Elements in Second array in between index 2 to 4 are --- RHN
Elements in second array after copying are --- emm

## Q7. Write a program to create an integer array containing 10 values. Then print all the prime numbers contained by the array. A prime number is a number, which can either be divided by 1 or by itself.

```
class Program7
{
    public static void main(String args[])
    {
        int num[]={2,4,5,6,7,9,11,13,14,16};
        int i,j;
        for(j=0;j<num.length;j++)
        {
            for(i=2; i<=num[j]; i++)
            {
                int n = num[j]%i;
                if(n == 0 )
                {
                    break;
                }
            }
            if(i == num[j])
            {
                System.out.print(" " + num[j]);
            }
        }
    }
}
```

## Execution:

D:\code\chapter3>javac Program7.java
D:\code\chapter3>java Program7

## Output:

2 5 7 11 13

## Q8. Write a program to create a dynamic array having initial capacity 5. Then, display the elements of that dynamic array and the size of the array.

```
import java.util.*;
class Program8
{
    public static void main(String args[])
    {
        Vector vect=new Vector(5,3);
        vect.addElement(new Integer(254));
        vect.addElement(new Double(214.25));
        vect.addElement(new Integer(142));
        vect.addElement(new Boolean(false));
        vect.addElement(new Integer(4));
        Enumeration e = vect.elements();
        System.out.println("Element objects present in this vector are : ");
    }
}
```
