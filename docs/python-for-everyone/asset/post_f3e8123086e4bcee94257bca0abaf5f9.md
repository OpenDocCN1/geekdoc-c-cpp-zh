
# Make sure there are no more values in the file.
line = inFile.readline()
if line != "" :
    raise RuntimeError("End of file expected.")

return data

There are three potential errors:

- The file might not start with an integer.
- There might not be a sufficient number of data values.
- There might be additional input after reading all data values.

In the first two cases, the int function raises a ValueError exception when we attempt to convert the input string to an integer value. Because this function does not know what to do in this case, it allows the exception to be sent to a handler elsewhere.

When we find that there is additional unexpected input, we raise a RuntimeError exception and specify an appropriate message. To see the exception handling at work, look at a specific error scenario:

- main calls readFile.
- readFile calls readData.
- readData calls int.
- There is no integer in the input, and int raises a ValueError exception.
- readData has no except clause. It terminates immediately.
- readFile has no except clause. It terminates immediately after executing the finally clause and closing the file.
- The first except clause in main is for an IOError exception. The exception that is currently being raised is a ValueError, and this handler doesn't apply.
- The next except clause is for an IOError exception, and execution resumes here. That handler prints a message to the user. Afterward, the user is given another chance to enter a file name. Note that the statements for processing the data have been skipped.

This example has separated the separation between error detection (in the readData function) and error handling (in the main function). In between the two is the readFile function, which simply passes the exceptions along.

## ch07/analyzedata.py

```
1 ##
2 # This program processes a file containing a count followed by data values.
3 # If the file doesn't exist or the format is incorrect, you can specify another file.
4 #
5
6 def main() :
7     done = False
8     while not done :
9         try :
10            filename = input("Please enter the file name: ")
11
12        data = readFile(filename)
# As an example for processing the data, we compute the sum.
total = 0
for value in data :
    total = total + value

print("The sum is", total)
done = True

except IOError :
    print("Error: file not found.")

except ValueError :
    print("Error: file contents invalid.")

except RuntimeError as error:
    print("Error:", str(error))

## Opens a file and reads a data set.
# @param filename the name of the file holding the data
# @return a list containing the data in the file

def readFile(filename) :
    infile = open(filename, "r")
    try :
        return readData(infile)
    finally :
        infile.close()

## Reads a data set.
# @param infile the input file containing the data
# @return the data set in a list

def readData(infile) :
    line = infile.readline()
    numberOfValues = int(line) # May raise a ValueError exception.
    data = []

    for i in range(numberOfValues) :
        line = infile.readline()
        value = int(line) # May raise a ValueError exception.
        data.append(value)

    # Make sure there are no more values in the file.
    line = infile.readline()
    if line != "" :
        raise RuntimeError("End of file expected.")

    return data

# Start the program.
main()
```

27. Why doesn't the readFile function handle any exceptions?
28. Consider the try/finally statement in the readFile function. Why was the file opened outside the try block?
29. Suppose the user specifies a file that exists and is empty. Trace the flow of execution in the analyzedata.py program.

**Practice It** Now you can try these exercises at the end of the chapter: R7.19, P7.13.

## WORKED EXAMPLE 7.2 Displaying a Scene File

Some drawing applications allow you to create and save a scene that consists of various objects that can later be changed by editing the individual objects. To save the scene, the program creates a data file that stores each object in the scene and its corresponding characteristics.

### Problem Statement

Develop a graphics program that can read the scene description from the text file and draw the scene in a graphics window.

![](img/750b92790cdabe8df976962ba8bc905d_410_0.png)

## Step 1 Understand the processing task.

To extract the scene data, you must first understand the format used for storing it.

Our file format stores data related to the canvas on multiple lines, and stores data for each object on a single line. For example, the following text file holds the data for the simple scene of a lamp post shown to the right.

```
# Lamp post scene
300
300
blue
# The grass area is a green rectangle.
rect, 0, 250, dark green, dark green, 300, 50
# The fixture is a yellow circle.
oval, 112, 50, yellow1, yellow1, 75, 75
# The lamp post is a rectangle with a big X for decoration.
rect, 130, 120, black, gray, 40, 150
line, 140, 140, red, 160, 160
line, 140, 160, red, 160, 140
# Text drawn at the bottom of the scene.
text, 52, 285, white, Sample figure file, with 6 objects
```

![](img/750b92790cdabe8df976962ba8bc905d_410_1.png)

The format assumes that there are no blank lines in the file, and a line beginning with a hash symbol (#) is a comment to be ignored. All non-comment lines contain data related to the scene. The first three lines, which are required, contain parameters related to the canvas: the width and height of the canvas, and the background color. Each additional non-comment line contains the parameters necessary to draw one of four objects: a line, rectangle, oval, or text.

The data fields for each object are on a single line, separated by commas. The first four fields are the same for all objects and include:

- the type of object,
- the x- and y-position as defined by the various canvas methods, and
- the outline color.

The type of object is indicated by one of the following strings: "line", "rect", "oval", or "text". Outline and fill colors must be specified by name.

The optional fields depend on the specific object. For a text object, there is one additional field, which is the text to be drawn. For a rectangle and an oval, there are three additional fields: the fill color and two integers that specify the width and height of the rectangle or the

## Step 2 Design the algorithm using a top-down approach.

At the top-level, the solution algorithm is rather simple:

- Open the scene file.
- Read the canvas parameters and configure the window.
- For each object in the scene
    - Read the object description and draw the object.

For simplicity, we specify the name of the file directly in the program. To make the program more useful, the name of the file should be obtained from the user either by way of a prompt or from the command line. We will create functions for the three main tasks of configuring the window, reading an object description, and drawing an object.

The main function implements this algorithm as follows:

```
def main() :
    infile = open("lampost.fig", "r")

    win = configureWindow(infile)
    canvas = win.canvas()

    objData = extractNextLine(infile)
    while objData != "" :
        drawObject(objData, canvas)
        objData = extractNextLine(infile)

    win.wait()
```

## Step 3 Create and configure the graphics window.

This is simply a matter of extracting the first three values from the input file and using them to create and configure the graphics window:

```
def configureWindow(infile) :
    # Extract the window size.
    width = int(extractNextLine(infile))
    height = int(extractNextLine(infile))

    # Extract the background color.
    color = extractNextLine(infile)
    color = color.strip()

    # Create the window and set the background color.
    win = GraphicsWindow(width, height)
    canvas = win.canvas()
    canvas.setBackground(color)

    # Return the window object.
    return win
```

The difficult part is the actual extraction of the data from the input file, which is described in the next step.

## Step 4 Extracting a non-comment line from the file.

Any line of the file that begins with a hash symbol is considered a comment. Extracting a single value or line of data is no longer as simple as reading a line from the file. Instead, we have
