You must call the wait method on the window object so that the window stays visible until the user is ready to close it.

To display a BMP image file, we need to load the byte values for each pixel in the image from the file and set the corresponding pixel in the image window. To begin the process, we open the binary file for reading and extract the necessary header information:

```
```python
# Open as a binary file.
imgFile = open(filename, "rb")
```
```

```
```python
# Extract the image information.
fileSize = readInt(imgFile, 2)
start = readInt(imgFile, 10)
width = readInt(imgFile, 18)
height = readInt(imgFile, 22)
```
```

The readInt function is a version of the algorithm introduced earlier for converting four successive bytes to an integer:

```
```python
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

The only difference is that we must use the seek method to first move the file marker to the position file where the related information is stored in the BMP file. The start value indicates the location of the first byte of the first pixel. To extract the individual bytes, we must move the marker to that position.

```
```python
imageFile.seek(start)
```
```

Now the individual pixels can be extracted and set in the image window:

```
```python
# The pixels are read starting with the bottom row.
for row in range(height - 1, -1, -1) :
    for col in range(width) :
        theBytes = imgFile.read(3) # Read the pixel bytes.
        blue = theBytes[0]
        green = theBytes[1]
        red = theBytes[2]

        # Set the corresponding pixel in the image window.
        imgwin.setPixel(row, col, red, green, blue)

# Skip the padding at the end of the row.
imgFile.seek(padding, SEEK_CUR)
```
```

The complete program is provided below. To try out the program, take one of your favorite images, use an image editor to convert to BMP format (or use queen-mary.bmp from the code files for this book), then run the program to view the image.