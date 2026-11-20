
for (int j = 0; j < 5; j++)
{
    two[j] = 2 * one[j] - 1;
    two[j + 5] = one[4 - j] + two[j];
}
System.out.print("Two contains: ");
for (int j = 0; j < 10; j++)
    System.out.print(two[j] + " ");
System.out.println();
}

26. What is the output of the following Java code?

```
final double PI = 3.14159;
double[] cylinderRadii = {3.5, 7.2, 10.5, 9.8, 6.5};
double[] cylinderHeights = {10.7, 6.5, 12.0, 10.5, 8.0};
double[] cylinderVolumes = new double[5];
for (int i = 0; i < 5; i++)
    cylinderVolumes[i] = 2 * PI * cylinderRadii[i] * cylinderHeights[i];
for (int i = 0; i < 5; i++)
    System.out.printf("%d %2f %2f %2f %n",
        (i + 1), cylinderRadii[i], cylinderHeights[i],
        cylinderVolumes[i]);
```

27. When an array is passed as an actual parameter to a method, what is actually being passed?

28. Suppose you have the following class:

```
public class NameList
{
    private String[] namesList;
    //Constructor with a variable length
    //formal parameter
    public NameList(String ... names)
    {
        namesList = names;
    }
    //Method to return namesList as a string
    public String toString()
    {
        String str = "";
        for (String name : namesList)
            str = str + name + "\n";
        return str;
    }
}
```

## What is the output of the following program?

```
public class Exercise28
{
    public static void main(String[] args)
    {
        String[] days = {"Sunday", "Monday", "Tuesday",
        "Wednesday", "Thursday",
        "Friday", "Saturday"};
        NameList familyMember =
        new NameList("William Johnson",
        "Linda Johnson",
        "Susan Johnson",
        "Alex Johnson");
        NameList friends =
        new NameList("Amy Miller",
        "Bobby Gupta",
        "Sheila Mann",
        "Chris Green",
        "Silvia Smith",
        "Randy Arora");
        NameList seasons =
        new NameList("Winter", "Spring",
        "Summer", "Fall");
        NameList emptyList = new NameList();
        NameList weekDays = new NameList(days);
        System.out.println("**********");
        System.out.println("\n******* Family Members "
        + "********");
        System.out.println(familyMember);
        System.out.println("\n******* Friends "
        + "********");
        System.out.println(friends);
        System.out.println("\n********** Seasons "
        + "**********");
        System.out.println(seasons);
        System.out.println("\n********** Empty Names List "
        + "**********");
        System.out.println(emptyList);
        System.out.println("\n********** Week Days "
        + "**********");
        System.out.println(weekDays);
    }
}
```

29. Consider the following declarations:

```
static final int CAR_TYPES = 5;
static final int COLOR_TYPES = 6;
double[][] sales = new double[CAR_TYPES][COLOR_TYPES];
```

- a. How many elements does the array sales have?
- b. What is the number of rows in the array sales?
- c. What is the number of columns in the array `sales`?
- d. To sum the sales by `CAR_TYPES`, what kind of processing is required?
- e. To sum the sales by `COLOR_TYPES`, what kind of processing is required?

30. Write Java statements that do the following:
- a. Declare an array `alpha` of 10 rows and 20 columns of type `int`.
- b. Initialize each element of the array `alpha` to 5.
- c. Store 1 in the first row and 2 in the remaining rows.
- d. Store 5 in the first column, and the value in each remaining column is twice the value of the previous column.
- e. Print the array `alpha` one row per line.
- f. Print the array `alpha` one column per line.

31. Consider the following declaration:
`int[][] beta = new int[3][3];`
What is stored in `beta` after each of the following statements executes?
- a.
```
for (int i = 0; i < 3; i++)
  for (int j = 0; j < 3; j++)
    beta[i][j] = 0;
```
- b.
```
for (int i = 0; i < 3; i++)
  for (int j = 0; j < 3; j++)
    beta[i][j] = i + j;
```
- c.
```
for (int i = 0; i < 3; i++)
  for (int j = 0; j < 3; j++)
    beta[i][j] = i * j;
```
- d.
```
for (int i = 0; i < 3; i++)
  for (int j = 0; j < 3; j++)
    beta[i][j] = 2 * (i + j) % 4;
```

32. In Java, as an actual parameter, can an array be passed by value?

33. Define a two-dimensional array named `temp` of 3 rows and 4 columns of type `int` such that the first row is initialized to 6, 8, 12, 9; the second row is initialized to 17, 5, 10, 6; and the third row is initialized to 14, 13, 16, 20.

34. Suppose that array `temp` is as defined in Exercise 33. Write Java statements to accomplish the following:
- a. Output the contents of the first row and first column element of `temp`.
- b. Output the contents of the first row and last column element of `temp`.
- c. Output the contents of the last row and first column element of `temp`.
- d. Output the contents of the last row and last column element of `temp`.

35. Suppose that you have the following declarations:

```
int[][] times = new int[30][7];
int[][] speed = new int[15][7];
int[][] trees = new int[100][7];
int[][] students = new int[50][7];
```

- a. Write the definition of the method print that can be used to output the contents of these arrays.
- b. Write the Java statements that call the method print to output the contents of the arrays times, speed, trees, and students.

36. What is the effect of the following statement? Vector<Double> list = new Vector<Double>();

37. Suppose that you have the following Vector object list:
list = ["One", "Two", "Three", "Four"];

What are the elements of list after the following statements execute?
list.addElement("Five");
list.insertElementAt("Six", 1);

38. Suppose that you have the following Vector object names:
names = ["Gwen", "Donald", "Michael", "Peter", "Susan"];

What are the elements of names after the following statements execute?
names.removeElementAt(1);
names.removeElement("Peter");

39. What is the output of the following program?

```
import java.util.Vector;
public class Exercise39
{
	public static void main(String[] arg)
	{
		Vector<String> strList = new Vector<String>();
		Vector<Integer> intList = new Vector<Integer>();

		strList.addElement("Hello");
		intList.addElement(10);
		strList.addElement("Happy");
		intList.addElement(20);
		strList.addElement("Sunny");
		intList.addElement(30);

		System.out.println("strList: " + strList);
		System.out.println("intList: " + intList);

		strList.insertElementAt("Joy", 2);

		intList.removeElement(20);
		System.out.println("strList: " + strList);
		System.out.println("intList: " + intList);
	}
}
```

## PROGRAMMING EXERCISES

- 1. Write a Java program that declares an array alpha of 50 elements of type double. Initialize the array so that the first 25 elements are equal to the square of the index variable, and the last 25 elements are equal to three times the index variable. Output the array so that 10 elements per line are printed.

- 2. Write a Java method, smallestIndex, that takes as its parameters an int array and its size, and returns the index of the (first occurrence of the) smallest element in the array. Also, write a program to test your method.

- 3. Write a Java method, lastLargestIndex, that takes as parameters an int array and its size and returns the index of the last occurrence of the largest element in the array. Also, write a program to test your method.

- 4. Write a program that reads a file consisting of students' test scores in the range 0–200. It should then determine the number of students having scores in each of the following ranges: 0–24, 25–49, 50–74, 75–99, 100–124, 125–149, 150–174, and 175–200. Output the score ranges and the number of students. Run your program with the following input data: 76, 89, 150, 135, 200, 76, 12, 100, 150, 28, 178, 189, 167, 200, 175, 850, 77, 99, 129, 149, 176, 200, 87, 35, 157, 189.

- 5. Write a program that prompts the user to input a string and then outputs the string in uppercase letters. (Use an array of characters or char[] to store the string.)

- 6. The history teacher at your school needs help grading a True/False test. The students' IDs and test answers are stored in a file. The first entry in the file contains the answers to the test in the following form:
TFFFFFTTTTTFTFTFTFTFT
Every other entry in the file is the student's ID, followed by a blank, followed by the student's responses. For example, the entry:
ABC54301 TFTFTFTT TFTFTFTFTFF
indicates that the student's ID is ABC54301 and the answer to question 1 is True, the answer to question 2 is False, and so on. This student did not answer question 9. The exam has 20 questions, and the class has more than 150 students. Each correct answer is awarded two points, each wrong answer gets –1 point, and no answer gets 0 points. Write a program that processes the test data. The output should be the student's ID, followed by the answers, followed by the test score, followed by the test grade. Assume the following grade scale: 90% – 100%, A; 80% – 89.99%, B; 70% – 79.99%, C; 60% – 69.99%, D, and 0% – 59.99%, F.
