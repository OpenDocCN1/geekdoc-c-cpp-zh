
- 4.32 When the user selects an item in a ListBox, the item's index is stored in the ListBox's SelectedIndex property. If no item is selected in the ListBox, the SelectedIndex property is set to -1.

## Chapter 5

- 5.1 You call the control's Items.Add method.

- 5.2 The control's Items.Count property holds the number of items stored in the ListBox.

- 5.3 You call the control's Items.Clear method.

- 5.4 An execution of the statements in the body of the loop

- 5.5 A variable that is used to store the number of iterations that a loop has performed

- 5.6 A loop that tests its Boolean expression before performing an iteration

- 5.7 Before

- 5.8 A loop that has no way of stopping and repeats until the program is interrupted

- 5.9 6; 5

- 5.10 Four times

- 5.11 Initialization, test, and update

- 5.12 Here is one possible set of answers:
  a. count = 0;
  b. count < 50;
  c. count++
  d. for (count = 0; count < 50; count++)
  {
      MessageBox.Show("I love to program");
  }

  Here is another possible set of answers:
  a. count = 1;
  b. count <= 50;
  c. count++
  d. for (count = 1; count <= 50; count++)
  {
      MessageBox.Show("I love to program");
  }

- 5.13 It would display the numbers 1, 2, 3, 4, and 5 in message boxes.

- 5.14 It would display the numbers 0, 100, 200, 300, 400, and 500 in message boxes.

- 5.15 A loop that tests its Boolean expression after it performs an iteration

- 5.16 The while loop is a pretest loop, and the do-while loop is a posttest loop. The do-while loop will always iterate at least one time.

- 5.17 One time

- 5.18 A file that data is written to. It is called an output file because the program stores output in it.

- 5.19 A file from which data is read; it is called an input file because the program gets input from the file.

- 5.20 Open the file, process the file, and close the file.

- 5.21 A text file contains data that has been encoded as text, using a scheme such as Unicode. A binary file contains data that has not been converted to text.

- 5.22 Sequential and direct (or random) access. When you work with a sequential access file, you access data from the beginning of the file to the end of the file. When you work with a direct access file, you can jump directly to any piece of data in the file without reading the data that comes before it.

- 5.23 StreamWriter

- 5.24 StreamReader

- 5.25 Its contents are erased.

- 5.26 Its contents are not erased.

- 5.27 The WriteLine method writes an item of data to a file and then writes a newline character. The Write method writes an item of data to a text file without writing a newline character.

- 5.28 File.OpenText

- 5.29 A file's read position marks the location of the next item that will be read from the file. When an input file is opened, its read position is initially set to the first item in the file.

- 5.30 With the StreamReader class's ReadLine method

- 5.31 With the StreamReader or StreamWriter class's Close method

- 5.32 Loop B is written in the correct form.

- 5.33 Most users of Windows are accustomed to using a dialog box to browse their disk for a file to open or for a location to save to a file. An Open and/or Save As dialog box allows the user of your application to easily specify a file name and location.

- 5.34 InitialDirectory: Specifies the directory to be initially displayed
  - Title: Specifies the text displayed in the title bar
  - Filename: When the user selects a file with the Open dialog box, the file's path and filename are stored in the control's Filename property. When the user specifies a location and filename with the Save As dialog box, the file's path and filename are stored in the control's Filename property.

- 5.35 If you call the Next method with no arguments, the method returns an integer that is somewhere between 0 and 2,147,483,647. Alternatively, you can pass an argument that specifies an upper limit to the generated number range.

- 5.36 A random floating-point number between 0.0 and 1.0 (not including 1.0)

- 5.37
  ```
  5.37 Random rand = new Random();
  randomNumber = rand.Next(100) + 1;
  ```

- 5.38
  ```
  5.38 Random rand = new Random();
  randomNumber = rand.Next(300) + 100;
  ```

- 5.39 The system time, retrieved from the computer's internal clock

- 5.40 It will always generate the same series of random numbers.

- 5.41 When a form is loaded into memory, before it is displayed

- 5.42 Double-click any area of the form in the Designer window, where there is no other control.

## Chapter 6

- 6.1 A void method simply executes a group of statements and then terminates. A value-returning method returns a value to the statement that called it.

- 6.2 A header and a body

- 6.3 You are causing the method to execute.

- 6.4 Control of the program goes back to the part of the program that called the method.

- 6.5 The overall task that the program is to perform is broken down into a series of subtasks.
  - Each subtask is examined to determine whether it can be further broken down into more subtasks. This step is repeated until no more subtasks can be identified.
  - Once all the subtasks have been identified, they are written in code.

- 6.6 A method uses arguments to pass data into the method using parameter variables.

- 6.7 Assignment compatibility applies to argument passing in the following ways:
  - You can pass only string arguments into string parameters.
  - You can pass int arguments into int parameters, but you cannot pass double or decimal arguments into int parameters.
  - You can pass either double or int arguments into double parameters, but you cannot pass decimal values into double parameters.
  - You can pass either decimal or int arguments to decimal parameters, but you cannot pass double arguments into decimal parameters.

- 6.8 The scope of a parameter variable is limited to the method in which it is declared.

- 6.9 A named argument is a parameter variable with a default value.

- 6.10 A copy is passed into the parameter variable, and it does not modify the original argument.

- 6.11 A reference parameter is a reference to the argument it was passed. Any changes done to the parameter are also done to the argument.

- 6.12 The calling method can communicate with the called method by passing an argument.
  The called method can communicate with the calling method by modifying the value of the argument via the reference parameter.

- 6.13 The ref keyword

- 6.14 An output parameter works like a reference parameter, but the value passed into it can be uninitialized and it must be set by the method before the method terminates.

- 6.15 A value-returning method returns a value to the caller. A value-returning method can be used to perform a calculation and then return the result.

- 6.16 The Boolean values true or false

- 6.17 Yes. A method can be written to return any type of data.

## Chapter 7

- 7.1 Value types and reference types

- 7.2 When you are working with a value type, you are using a variable that holds a piece of data, but when you are working with a reference type, you are using two things:
  - An object that is created in memory
  - A variable that references the object

- 7.3 The object is like the kite, and the variable that references the object is like the spool of string.

- 7.4 Reference type

  ```
  decimal monthlyPay;
  ```

  ```
  monthlyPay = new decimal[12];
  ```

  ```
  const int SIZE = 12;
  double[] monthlyPay = new decimal[SIZE];
  ```

  ```
  string [] fullName = ( "John", "Quincy", "Adams" );
  ```

- 7.9 In any of the following circumstances, you should use a for loop to process the array:
  - To change the contents of an array element
  - To work through the array elements in reverse order
  - To access some of but not all the array elements
  - To simultaneously work with two or more arrays within the loop

- 7.10 When an object is no longer referenced, it becomes eligible for garbage collection.

- 7.11 A reference to the array

- 7.12 Because arrays are always passed by reference, a method that receives an array as an argument has access to the actual array.

- 7.13 The receiving method not only has access to the array, but it also has access to the reference variable that was used to pass the array.

- 7.14 A method of locating a specific item in a larger collection of data

- 7.15 A technique for scanning through an array and rearranging its contents in some specific order

- 7.16 The values in the array must be sorted in ascending order.

- 7.17 200 rows and 100 columns

  ```
  values [199] [99] = 50;
  ```

  ```
  int[,] values = { { 12, 24, 32, 21, 42 },
  { 99, 8, 68, 32, 92 },
  { 95, 34, 21, 11, 7 } };
  ```

- 7.20 In a traditional two-dimensional array, each row has the same number of columns.

  ```
  int[][] values = new int [3][];
  values[0] = new int[3] ( 2, 4, 6 );
  values[1] = new int[4] ( 3, 5, 7, 9 );
  values[2] = new int[5] ( 5, 9, 11, 17, 21 );
  ```
