
Patients. Sort them in patient ID number order and display them all, including a total amount owed. Save the program as PatientDemo.cs.

- b. Using the Patient class as a base, derive an InsuredPatient class. An InsuredPatient contains all the data of a Patient, plus fields to hold an insurance company name and the percentage of the hospital bill the insurance company will pay. Insurance payments are based on the following table:

| Insurance Company | Portion of bill paid by insurance (%) |
| :--- | :--- |
| Wrightstown Mutual | 80 |
| Red Umbrella | 60 |
| All other companies | 25 |

Create an array of five InsuredPatient objects. Prompt the user for all the patient data, plus the name of the insurance company; the insurance company set accessor determines the percentage paid. Override the parent class ToString() method to include the name of the insurance company, the percent paid, and the amount due after the insurance has been applied to the bill. Sort all the records in ID number order and display them with a total amount due from all insured patients. Save the program as PatientDemo2.cs.

- c. Write an application that uses an extension method for the Patient class. The method computes and returns a Patient's quarterly insurance payment (one-fourth of the annual premium). The application should allow the user to enter data for five Patients and then display all the Patient data for each, including the quarterly payment. Save the program as PatientDemo3.cs.

- 6. Create an abstract class called GeometricFigure. Each figure includes a height, a width, and an area. Provide get and set accessors for each field except for area; the area is computed and is read-only. Include an abstract method named ComputeArea() that computes the area of the GeometricFigure. Create three additional classes:
  - A Rectangle is a GeometricFigure whose area is determined by multiplying width by height.
  - A Square is a Rectangle in which the width and height are the same. Provide a constructor that accepts both height and width, forcing them to be equal if they are not. Provide a second constructor that accepts just one dimension and uses it for both height and width. The Square class uses the Rectangle's ComputeArea() method.
  - A Triangle is a GeometricFigure whose area is determined by multiplying the width by half the height.

Create an application that demonstrates creating objects of each class. After each is created, pass it to a method that accepts a GeometricFigure argument in which the figure's data is displayed. Change some dimensions of some of the figures and pass each to the display method again. Save the program as ShapesDemo.cs.

- 7. Create an interface named IRecoverable. It contains a single method named Recover(). Create classes named Patient, Furniture, and Football; each of these classes implements IRecoverable. Create each class's Recover() method to display an appropriate message. For example, the Patient's Recover() method might display “I am getting better.” Write a program that declares an object of each of the three types and uses its Recover() method. Save the file as RecoveringDemo.cs.

- 8. Create an interface named ITurnable. It contains a single method named Turn(). Create classes named Page, Corner, Pancake, and Leaf; each of these classes implements ITurnable. Create each class's Turn() method to display an appropriate message. For example, the Page's Turn() method might display “You turn a page in a book.” Write a program that declares an object of each of the four types and uses its Turn() method. Save the file as TurningDemo.cs.

- 9. Create an abstract class named Salesperson. Fields include first and last names; the Salesperson constructor requires both these values. Include properties for the fields. Include a method that returns a string that holds the Salesperson's full name—the first and last names separated by a space. Then perform the following tasks:
  - Create two child classes of Salesperson: RealEstateSalesperson and GirlScout. The RealEstateSalesperson class contains fields for total value sold in dollars and total commission earned (both of which are initialized to 0), and a commission rate field required by the constructor. The GirlScout class includes a field to hold the number of boxes of cookies sold, which is initialized to 0. Include properties for every field.
  - Create an interface named ISell that contains two methods: SalesSpeech() and MakeSale(). In each RealEstateSalesperson and GirlScout class, implement SalesSpeech() to display an appropriate one- or two-sentence sales speech that the objects of the class could use. In the RealEstateSalesperson class, implement the MakeSale() method to accept an integer dollar value for a house, add the value to the RealEstateSalesperson's total value sold, and compute the total commission earned. In the GirlScout class, implement the MakeSale() method to accept an integer representing the number of boxes of cookies sold and add it to the total field.
  - Write a program that instantiates a RealEstateSalesperson object and a GirlScout object. Demonstrate the SalesSpeech() method with each object, then use the MakeSale() method two or three times with each object. Display the final contents of each object's data fields. Save the file as SalespersonDemo.cs.

## DEBUGGING EXERCISES

Each of the following files in the Chapter 08 folder on your Student Disk has syntax and/or logical errors. In each case, determine the problem and fix the program. After you correct the errors, save each file using the same filename preceded with Fixed. For example, DebugEight01.cs will become FixedDebugEight01.cs.

- a. DebugEight01.cs
- b. DebugEight02.cs
- c. DebugEight03.cs
- d. DebugEight04.cs

## UP FOR DISCUSSION

- 1. In this chapter, you learned the difference between `public`, `private`, and `protected` class members. Why are some programmers opposed to classifying class members as `protected`? Do you agree with them?
- 2. Playing computer games has been shown to increase the level of dopamine in the human brain. High levels of this substance are associated with addiction to drugs. Suppose you work for a company that manufactures games and it decides to research how its games can produce more dopamine in the brains of players. Would you support the company’s decision?
- 3. If you are completing all the programming exercises at the ends of the chapters in this book, you know that it takes a lot of time to write and test programs that work. Professional programs require even more hours of work. In the workplace, programs frequently must be completed by strict deadlines—for example, a tax-calculating program must be completed by year’s end, or an advertising Web site must be completed by the launch of the product. Programmers often find themselves working into the evenings or weekends to complete rush projects at work. How would you feel about having to do this? What types of compensation would make the extra hours worthwhile for you?
- 4. Suppose your organization asks you to develop a code of ethics for the Information Technology Department. What would you include?

## EXCEPTION HANDLING

### In this chapter you will:

- Learn about exceptions and the `Exception` class
- Purposely generate a `SystemException`
- Learn about traditional error-handling methods
- Learn about object-oriented exception-handling methods
- Use the `Exception` class's `ToString()` method and `Message` property
- Catch multiple `Exceptions`
- Use the `finally` block
- Handle an `Exception` with a loop
- Throw an `Exception`
- Trace `Exceptions` through the call stack
- Create your own `Exception` classes
- Rethrow `Exceptions`

While visiting Web sites, you have probably seen an unexpected and cryptic message that announces an error and then shuts down your browser immediately. Perhaps something similar has happened to you while using a piece of application software. Certainly, if you have worked your way through all of the programming exercises in this book, you have encountered such errors while running your own programs. When a program just stops, it is aggravating, especially when you lose data you have typed and the program error message seems to indicate the program “knows” exactly what is wrong. You might grumble, “If it knows what is wrong, why doesn’t it just fix it?” In this chapter, you will learn how to handle these unexpected error conditions so your programs can be more user-friendly than those that simply shut down in the face of errors.

## UNDERSTANDING EXCEPTIONS

An exception is any error condition or unexpected behavior in an executing program. The programs you write can generate many types of potential exceptions, including when:

- Your program asks for user input, but the user enters invalid data.
- The program attempts to divide a value by zero.
- You attempt to access an array with a subscript that is too large or too small.
- You calculate a value that is too large for the answer’s variable type.

These errors are called exceptions because presumably, they are not usual occurrences; they are “exceptional.” The object-oriented techniques used to manage such errors make up the group of methods known as exception handling.

Managing exceptions involves an oxymoron: you must expect the unexpected.

In C#, all exceptions are objects that are instances of the Exception class or one of its derived classes. An exception condition generates an object that encapsulates information about the error. Like all other classes in the C# programming language, the Exception class is a descendant of the Object class. The Exception class has several descendant classes of its own, many with unusual names such as CodeDomSerializerException, SUDSParserException, and SoapException. Others have names that are more easily understood, such as IOException (for input and output errors), InvalidPrinterException (for when a user requests an invalid printer), and PathTooLongException (used when the path to a file contains more characters than a system allows). C# has more than 100 defined Exceptions; Table 9-1 lists just a few to give you an idea of the wide variety of circumstances they cover.

Errors you discover when compiling a program are not run-time errors; only execution-time errors are called exceptions.

Table 9-1 uses the term “thrown,” which is explained later in this chapter.

Most exceptions you will use derive from three classes:

- The predefined Common Language Runtime exception classes derived from SystemException
- The user-defined application exception classes you derive from ApplicationException
- The Exception class, which is the parent of SystemException and ApplicationException
