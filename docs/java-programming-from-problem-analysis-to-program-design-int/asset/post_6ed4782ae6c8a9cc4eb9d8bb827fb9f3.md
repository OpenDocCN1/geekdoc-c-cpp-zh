
13. a. 4; b. 26; c. 10 4 0; d. 0

15. a. 14; b. 15; c. 30

17. A void method can have a return statement. If a void method has a return statement, then it must be of the form return;, it should not return any value.

19. 12
35
14
8
10

21. 1
2
6
24
120

23. Method headings:
`public static void main(String[] args)`
`public static void hello(int first, double second, char ch)`

Method bodies:
main: starts at Line 4 ends at Line 13
hello: starts at Line 16 ends at Line 20

Method definitions:
main: starts at Line 3 ends at Line 13
hello: starts at Line 14 ends at Line 20

Formal parameters:
main: args
hello: first, second, ch

Actual parameters:
x, y, z
x + 2, y - 3.5, 'S'

Method calls: Statements in Lines 9 and 11
`hello(x, y, z); //Line 9`
`hello(x + 2, y - 3.5, 'S'); //Line 11`

Local variables:
main: x, y, z
hello: num, y

```
-14 20 126
15 40 407
15 80 1627
70 160 6412
```

- a. Take Programming I.
- b. Take Programming II.
- c. Take Invalid input. You must enter a 1 or 2
- d. Take Invalid input. You must enter a 1 or 2

| Identifier | Visibility in traceMe | Visibility in main |
|---|---|---|
| main | Y | Y |
| local variables of main | N | Y |
| traceMe (function name) | Y | Y |
| x (traceMe's formal parameter) | Y | N |
| y (traceMe's formal parameter) | Y | N |
| z (traceMe's local variable) | Y | N |

```java
public static void func(double x, double y)
{
    if (x != 0)
        System.out.println(y / x);
    else
        System.out.println("Because the first number is 0, "
            + "we cannot divide the second "
            + "number by the first number.");
}
```

## Chapter 8

- 1. a. False; b. False; c. True; d. False; e. False

- 3. Constructors have no type. Therefore the definition of the constructor with parameters should be:

```java
public AA(int a, int b)
{
    x = a;
    y = b;
}
```

- 5. a. i. Constructor at Line 1. ii. Constructor at Line 3. iii. Constructor at Line 4.

```java
public CC() {
    u = 0;
    v = 0;
    w = 0.0;
}
```

```java
public CC(int a) {
    u = a;
    v = 0;
    w = 0.0;
}
```

```java
public CC(int a, int b) {
    u = a;
    v = b;
    w = 0.0;
}
```

```java
public CC(int a, int b, double d) {
    u = a;
    v = b;
    w = d;
}
```

- 7. Automobile

- 9. One.

- 11. a. It creates the object c1, and the instance variables hr, min, and sec are initialized to 0. b. It creates the object c2. The instance variable hr is initialized to 5, the instance variable min is initialized to 12, and the instance variable sec is initialized to 30. c. The values of the instance variables hr, min, and sec of the object c1 are set to 3, 24, and 36, respectively. d. The value of the instance variables hr of the object c2 is set to 9.

- 13. In Java, a class combines data and operations on data in a single unit. Typically, we do not want the user to directly manipulate the data, so data members are declared as private. To allow the users to manipulate the private members of a class, the user is provided with public members. Therefore, we need both public and private members in a class.

- 15. 06:23:17
- 06:23:17

- 17. In shallow copying, two or more reference variables of the same type point to the same object.

- 19. Both aa and bb point to the object bb.

- 21. The purpose of the copy constructor is to initialize an object, when the object is instantiated, using an existing object of the same type.

- 23. No.

- 25. public class Stock
{
    private String name;
    private double previousPrice;
    private double closingPrice;
    private int numberOfShares;

    Stock()
    {
        name = "";
        previousPrice = 0.0;
        closingPrice = 0.0;
        numberOfShares = 0;
    }

    Stock(String n, int prePr, int clPr, double shares)
    {
        name = n;
        previousPrice = prePr;
        closingPrice = clPr;
        numberOfShares = shares;
    }

    public void setName(String n)
    {
        name = n;
    }

    public void setPreviousPrice(double p)
    {
        previousPrice = p;
    }

    public void setClosingPrice(double c)
    {
        closingPrice = c;
    }

    public void setNumberOfShare(int ns)
    {
        numberOfShares = ns;
    }

    public String getName()
    {
        return name;
    }

    public int getPreviousPrice()
    {
        return previousPrice;
    }

    public double getClosingPrice()
    {
        return closingPrice;
    }

    public int getNumberOfShare()
    {
        return numberOfShares;
    }

    public double shareValues()
    {
        return numberOfShares * closingPrice;
    }

    public double percentGain()
    {
        return (previousPrice - closingPrice) / previousPrice * 100;
    }

    public String toString()
    {
        return ("Stock Name: " + name
                + "\\nPrevious Price: " + previousPrice
                + "\\nClosing Price: " + closingPrice
                + "\\nNumber Of Shares: " + numberOfShares);
    }

## Chapter 9

- 1. a. True; b. True; c. True; d. True; e. False; f. False; g. True

- 3. a. This declaration is correct.
   b. The final declaration should be: final int SIZE = 100;
   c. This declaration should be: int[] numList = new int[10]
   d. This declaration is correct.
   e. This declaration should be: double[] scores = new double[50];

- 5. 0 to 49

- 7. -3 -1 3 5
     5 -1 8 3 -1

- 9. a. funcOne(list, 50);
   b. System.out.print (funcSum(50, list[3]));
   c. System.out.print(funcSum(list[29], list[9]));
   d. funcTwo(list, Alist);

- 11. The elements of list are: 5, 6, 9, 19, 23, 37

- 13. One contains: 3 8 13 18 23
      Two contains: 5 15 25 35 45 28 33 38 43 48

- 15. for (int i = 1; i < 9; i++)
        if (scores[i] > scores[i + 1])
            System.out.println(i + " and " + (i + 1)
                + " elements of scores are out of order.");

- 17. a. Valid   b. Invalid   c. Invalid   d. Valid

- 19. 0 -2
      1 6
      2 -12
      3 1
      4 13

- 21. a. Valid   b. Valid   c. Invalid   d. Valid

```java
23. int sum = 0;

int maxIndex;
int max;

for (int j = 0; j < 10; j++)
    cars[j] = inFile.nextInt();

for (int j = 0; j < 10; j++)
    sum = sum + cars[j];

System.out.println("The total number of cars sold = " + sum);

max = cars[0];

for (int j = 1; j < 10; j++)
    if (max < cars[j])
        max = cars[j];

System.out.print("The salesperson(s) selling the maximum "
    + "number of cars: ");

for (int j = 0; j < 10; j++)
    if (max == cars[j])
        System.out.print(j + ", ");
System.out.println();
```

- 25. One contains: 3 8 13 18 23 Two contains: 5 15 25 35 45 28 33 38 43 48

- 27. The base address of the array.

- 29.
  - a. 30
  - b. 5
  - c. 6
  - d. row
  - e. column

- 31. a. beta is initialized to zero.
   b. First row of beta: 0 1 2
      Second row of beta: 1 2 3
      Third row of beta: 2 3 4
   c. First row of beta: 0 0 0
      Second row of beta: 0 1 2
      Third row of beta: 0 2 4
   d. First row of beta: 0 2 0
      Second row of beta: 2 0 2
      Third row of beta: 0 2 0

```java
int[][] temp = {{6, 8, 12, 9},
        {17, 5, 10, 6},
        {14, 13, 16, 20}};
```

```java
public static void print(int[][] x, int rowSize, int columnSize)
{
    for (int i = 0; i < rowSize; i++)
    {
        for (int j = 0; j < columnSize; j++)
            System.out.print(x[i][j] + " ");
        System.out.println();
    }
}
```

```java
print(times, 30, 7);
print(speed, 15, 7);
print(trees, 100, 7);
print(students, 50, 7);
```

```java
list = {"One", "Six", "Two", "Three", "Four", "Five"};
```

```java
strList: [Hello, Happy, Sunny]
intList: [10, 20, 30]
strList: [Hello, Happy, Joy, Sunny]
intList: [10, 30]
```

## Chapter 10

a. False; b. False; c. False; d. True

Some of the data members that can be added to the class Employee are:
department, salary, employeeCategory (such as supervisor and president),
and employeeID. Some of the methods are: setInfo, getSalary,
getEmployeeCategory, and setSalary.

5.

![](img/385f0ac1812333f7bf8ea10e955cbe13_1053_0.png)
