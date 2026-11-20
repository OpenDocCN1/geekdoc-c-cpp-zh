
![](img/da3db8c23c9184c7b36b2733f0aad18a_634_0.png)

Notice how the variables are just “glommed” together. To read these variables back into an application would require a bit of tricky programming. Later, we discuss the use of delimiters to separate variables, so individual variables can be easily identified.

## test2.txt (uses WriteLine)

![](img/da3db8c23c9184c7b36b2733f0aad18a_634_1.png)

Having each variable on a separate line makes each variable easily identifiable. This is the preferred way of writing variables to disk.

## Sequential File Input (Variables)

In the previous section, we saw that if the **Write** method is used to write variables to disk, you obtain one long concatenated line. We need to use special techniques (parsing) to recover variable values from such a line. We discuss those methods next. In this section, we discuss reading variables written to a file using the WriteLine method, a single variable on each line. To **read variables** from a sequential file, we essentially reverse the write procedure. First, open the file using a **StreamReader**: `StreamReader inputFile = new StreamReader(myFile);`

where inputFile is the returned file object and myFile is a valid path to the file.

If the file you are trying to open does not exist, an error will occur. A way to minimize errors is to use the **OpenFileDialog** control to insure the file exists before trying to open it.

When all values have been read from the sequential file, it is closed using: `inputFile.Close();`

Variables are read from a sequential file in the same order they were written. Hence, to read in variables from a sequential file, you need to know:

- How many variables are in the file
- The order the variables were written to the file
- The type of each variable in the file

If you developed the structure of the sequential file (say for a configuration file), you obviously know all of this information. And, if it is a file you generated from another source (spreadsheet, database), the information should be known. If the file is from an unknown source, you may have to do a little detective work. Open the file in a text editor and look at the data. See if you can figure out what is in the file.

Many times, you may know the order and type of variables in a sequential file, but the number of variables may vary. For example, you may export monthly sales data from a spreadsheet. One month may have 30 variables, the next 31 variables, and February would have 28 or 29. In such a case, you can read from the file until you reach an end-of-file condition. To determine whether we have reached the end of the file, we call the **Peek** method of the **StreamReader** object. The Peek method reads the next character, Peek returns -1.

Variables are read from a sequential file using the **ReadLine** method. The syntax for our example file is:

```
myVariableString = inputFile.ReadLine();
```

where myVariableString is the **string** representation of the variable being read. To retrieve the variable value from this string, we need to convert the string to the proper type. Conversions for **int**, **double** and **bool** variables are:

```
myintVariable = Convert.ToInt32(myVariableString);
```

```
mydoubleVariable = Convert.ToDouble(myVariableString);
```

```
myboolVariable = Convert.ToBoolean(myVariableString);
```

Example using ReadLine method: int a;

```
string b;
double c, e;
bool d;
StreamReader inputFile = new StreamReader("testout.txt");
a = Convert.ToInt32(inputFile.ReadLine());
b = inputFile.ReadLine();
c = Convert.ToDouble(inputFile.ReadLine());
d = Convert.ToBoolean(inputFile.ReadLine());
e = Convert.ToDouble(inputFile.ReadLine());
inputFile.Close();
```

This code opens the file testout.txt (in the Bin\Debug folder) and sequentially reads five variables. Notice how the ReadLine method is used directly in the conversions. Also notice, the string variable b (obviously) requires no conversion.

## Example 7-2

### Reading Variables from Sequential Files

- 1. Start a new project. We will build an application that opens and reads in the data file written using WriteLine in Example 7-1. As a first step, copy that file (test2.txt) into the **Bin\Debug** folder in your new project's folder (you may have to create the folder first). We want these files to be in our application path, so we can use the **Application.StartupPath** parameter to open them.

![](img/da3db8c23c9184c7b36b2733f0aad18a_641_0.png)

- 2. Add a list control and a button control to the form so it looks like this:

- 3. Set the properties of the form and each control:

### Form1

| Property | Value |
|----------|-------|
| Name | frmRead |
| FormBorderStyle | FixedSingle |
| StartPosition | CenterScreen |
| Text | Sequential File Input |

### listBox1

| Property | Value |
|----------|-------|
| Name | lstInput |

### button1

| Property | Value |
|----------|-------|
| Name | btnRead |
| Text | &Read Data |

The form should look something like this:

![](img/da3db8c23c9184c7b36b2733f0aad18a_642_0.png)

- 4. Add this line at the top of the code window with the other using statements: using System.IO;

- 5. Use this code in the btnRead Click event: private void btnRead_Click(object sender, EventArgs e)

```
{
    int v1;
    string v2;
    double v3;
    int v4;
    bool v5;
    string v6;
    // open file
    lstInput.Items.Clear();
    StreamReader inputFile = new StreamReader(Application.StartupPath + "\\test2.txt"); v1 = Convert.ToInt32(inputFile.ReadLine());
    v2 = inputFile.ReadLine();
    v3 = Convert.ToDouble(inputFile.ReadLine());
    v4 = Convert.ToInt32(inputFile.ReadLine());
    v5 = Convert.ToBoolean(inputFile.ReadLine());
    v6 = inputFile.ReadLine();
    lstInput.Items.Add("v1 = " + v1.ToString());
    lstInput.Items.Add("v2 = " + v2.ToString());
    lstInput.Items.Add("v3 = " + v3.ToString());
    lstInput.Items.Add("v4 = " + v4.ToString());
    lstInput.Items.Add("v5 = " + v5.ToString());
    lstInput.Items.Add("v6 = " + v6.ToString());
    inputFile.Close();
}
```

This code opens the file, then reads and converts the six variables. The variable values are written in the list box control.

- 6. Save the application (saved in Example 7-2 folder in LearnVCS\VCS Code\Class 7 folder). Run the application - you may get this error message when you click Read Data:

![](img/da3db8c23c9184c7b36b2733f0aad18a_643_0.png)

Remember that the project expects the input file to be in the application path. If you forgot to copy that file (from our previous example's directory) into this example's Bin\Debug directory, do that now. Copy test2.txt (from Example 7-1) into the Bin\Debug folder for Example 7-2. Then, try running again.

With successful running, you should see:

![](img/da3db8c23c9184c7b36b2733f0aad18a_643_1.png)

Notice how each of the six variables was read in and properly converted.

## Parsing Data Lines

In Example 7-1, we saw that variables written to sequential files using the Write method are concatenated in one long line. Many times, data files you receive from other applications will also have several variables in one line. How can we read variables in such formats? One possible correction for this problem is to restructure the file so each variable is on a single line and it can be read using techniques like those in Example 7-2. But, many times this is not possible. If the file is coming from a source you have no control over, you need to work with what you are given. But, there’s still hope. You can do anything with Visual C#!

The approach we take is called parsing a line. We read in a single line as a long string. Then, we successively remove substrings from this longer line that represent each variable. To do this, we still need to know how many variables are in a line, their types and their location in the line. The location can be specified by some kind of delimiter (a quote, a space, a slash) or by an exact position within the line. All of this can be done with the Visual C# string functions (you may want to review these – they are in Class 2). Though here we are concerned with lines read from a sequential file, note these techniques can be applied to any string data type in Visual C#.

The first thing we need to do is open the file with the lines to be parsed and read in each line as a string. This is exactly what we did in reading variables written to a file using the WriteLine method. The file is opened using StreamReader objects. Once the file (inputFile) is opened a line is read using the ReadLine method: myLine = inputFile.ReadLine();

Once we have the line (myLine) to parse, what we do with it depends on what we know. The basic idea is to determine the bounding character positions of each variable within the line. Character location is zero-based, hence the first character in a string is character 0. If the first position is fp and the last position is lp, the substring representation of this variable (variableString) can be found using the Visual C# Substring method: variableString = myLine.Substring(fp, lp - fp + 1);

Recall this says return the substring in myLine that starts at position fp and is lp - fp + 1 characters long. Once we have extracted variableString, we convert it to the proper data type.

So, how do you determine the starting and ending positions for a variable in a line? The easiest case is when you are told by those providing the file what ‘columns’ bound certain data. This is common in engineering data files. Otherwise, you must know what ‘delimits’ variables. You can search for these delimiters using the IndexOf and LastIndexOf methods. A common delimiter is just a lot of space between each variable (you may have trouble retrieving strings containing space). Other delimiters include slashes, commas, pound signs and even exclamation points. The power of Visual C# allows you to locate any delimiters and extract the needed information As variables are extracted from the input data line, we sometimes shorten the line (excluding the extracted substring) before looking for the next variable To do this, we again use the Substring method. If lp was the last position of the substring removed from left side of myLine, we shorten this line using: myLine = myLine.Substring(lp + 1, myLine.Length - lp - 1).Trim();

This removes the first lp characters from the left side of myLine. The Trim method removes any leading and/or trailing spaces and myLine is replaced by the shortened line. Notice by shortening the string in this
