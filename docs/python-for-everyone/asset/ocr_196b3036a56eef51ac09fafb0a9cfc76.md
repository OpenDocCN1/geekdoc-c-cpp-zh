to skip over any comments and extract the first non-comment line. Because this has to be done every time we read from the file, we will create a helper function to perform the task.

To skip over the comments, we read a line from the file and test to see if the first character is a hash sign. If it is not, the line is returned. If it is a hash symbol, we read and test another line until we find a non-comment line or the end of file is reached:

```
## Extracts a single non-comment line from the text file.
# @param infile the text file containing the scene description
# @return the next non-comment line as a string or the empty string if the
# end of file was reached
#
def extractNextLine(infile) :
    line = infile.readline()
    while line == "" or line[0] == "#" :
        line = infile.readline()
return line
```

# Step 5 Read an object description and draw the object.

Each non-comment line of the data file (other than the three canvas parameters) contains an object description. After reading the line, it can be split into five parts—the first four fields shared by all of the objects and the remaining fields in the fifth part of the split. We do this because the last field of a text object contains the string to be drawn and that string may contain a comma. To prevent the comma from resulting in an additional split, we limit the number of splits to four and keep the string for the text object intact.

After splitting the original string, we set the outline color for the object, because all objects have an outline color. Next, we check the type of object being drawn. If the object is a text object, we simply draw the string in the last part of the split. For the other object types, the string will contain two or three values. These will be the x- and y-coordinates for the end point of the line or the fill color, width, and height of the rectangle or oval. We split the string again to retrieve these values. The function for reading the description and drawing the objects is:

```
## Draws a single object on the canvas based on the description extracted
# from a scene file.
# @param objData a string containing the description of an object
# @param canvas the canvas on which to draw
#
def drawObject(objData, canvas) :
    # Extract the object data. All objects share the first 4 fields.
    parts = objData.split(":", 4) # Split into 5 parts.
    objectType = parts[0].strip()
    x = int(parts[1])
    y = int(parts[2])
    outline = parts[3].strip()
    params = parts[4].strip()
    # Set the object color. All objects have an outline color.
    canvas.setOutline(outline)
    # The last substring from the split contains the parameters for the
    # given object, which depends on the type of the object.
    if objType == "text" :
        canvas.drawText(x, y, params)
    else :
        values = params.split(".")
        if objType == "line" :
            endX = int(values[0])
            endY = int(values[1])
            canvas.drawLine(x, y, endX, endY)
```