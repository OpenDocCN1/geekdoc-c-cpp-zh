```
# Process the individual pixels.
for row in range(height):    # For each scan line
    for col in range(width):   # For each pixel in the line
        processPixel(imgFile)

# Skip the padding at the end.
imgFile.seek(padding, SEEK_CUR)
imgFile.close()
```

```
# Processes an individual pixel.
# param imgFile the binary file containing the BMP image
def processPixel(imgFile) :
    # Read the image as individual bytes.
    theBytes = imgFile.read(3)
    blue = theBytes[0]
    green = theBytes[1]
    red = theBytes[2]
```

```
# Process the pixel.
newBlue = 255 - blue
newGreen = 255 - green
newRed = 255 - red

# Write the pixel.
imgFile.seek(-3, SEEK_CUR)    # Go back 3 bytes to the start of the pixel.
imgFile.write(bytes([newBlue, newGreen, newRed]))
```

```
# Gets an integer from a binary file.
# param imgFile the file
# param offset the offset at which to read the integer
# Return the integer starting at the given offset
def readInt(imgFile, offset) :
    # Move the file pointer to the given byte within the file.
    imgFile.seek(offset)

    # Read the 4 individual bytes and build an integer.
    theBytes = imgFile.read(4)
    result = 0
    base = 1
    for i in range(4) :
        result = result + theBytes[i] * base
        base = base * 256

    return result
```

```
# Start the program.
main()
```

![](bbox=[0.07, 0.81, 0.22, 0.91])

17. In plain English, what does the following code segment do?
```python
binfile.seek(0)
binfile.write(bytes([0]))
```

18. How would you modify the imageproc.py program to flip the green and blue values of each pixel for a psychedelic effect?