

### 图3 24位真彩色图像的BMP文件格式

merely three pixels, one cyan, one red, and one medium gray, the row would be encoded as

```
255 255 0 0 0 255 128 128 128 x y z
```

where x y z are padding bytes to bring the row length up to 12, a multiple of 4. It is these little twists that make working with real-life file formats such a joyful experience.

## 7.4.4 读取和显示 BMP 图像

To illustrate the processing of a binary file, we will create a Python program that can be used to display a BMP image file. The graphics module provided with your book can be used to create an image window that displays a digital image. To create the window, you use the command

```python
imgwin = ImageWindow(width, height)
```

This creates a window with a blank image of size width x height. The individual pixels of the image can be set to a specific color using the setPixel method. For example, to set the pixel in row 0, column 10 (counting from the top and left edges) to red, use these statements:

```python
row = 0
col = 10
red = 255
green = 0
blue = 0
imgwin.setPixel(row, col, red, green, blue)
```

Note that the order of the three color components (red/green/blue) are in the reverse order of how they are specified in a BMP image file. The ordering used with this method is the more traditional style.

This program (ch07/drawtriangle.py) creates an image of a red and a green triangle:

```python
from graphics import ImageWindow

imgwin = ImageWindow(200, 200)

for row in range(200) :
    for col in range(0, row) :
        imgwin.setPixel(row, col, 255, 0, 0)
        imgwin.setPixel(200 - row, 200 - col, 0, 255, 0)

imgwin.wait()
```

![](img/750b92790cdabe8df976962ba8bc905d_394_0.png)

You must call the wait method on the window object so that the window stays visible until the user is ready to close it.

To display a BMP image file, we need to load the byte values for each pixel in the image from the file and set the corresponding pixel in the image window. To begin the process, we open the binary file for reading and extract the necessary header information:

```python
# Open as a binary file.
imgFile = open(filename, "rb")
```

```python
# Extract the image information.
fileSize = readInt(imgFile, 2)
start = readInt(imgFile, 10)
width = readInt(imgFile, 18)
height = readInt(imgFile, 22)
```

The readInt function is a version of the algorithm introduced earlier for converting four successive bytes to an integer:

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

The only difference is that we must use the seek method to first move the file marker to the position in the file where the related information is stored in the BMP file. The start value indicates the location of the first byte of the first pixel. To extract the individual bytes, we must move the marker to that position.

```python
imgFile.seek(start)
```

Now the individual pixels can be extracted and set in the image window:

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

The complete program is provided below. To try out the program, take one of your favorite images, use an image editor to convert to BMP format (or use queen-mary.bmp from the code files for this book), then run the program to view the image.

### ch07/viewimg.py

```python
##
# This program loads a BMP image and displays it in an image window.
#
from graphics import ImageWindow
from sys import exit
from os import SEEK_CUR

def main() :
    filename = input("Please enter the file name: ")

    # Open as a binary file.
    imgFile = open(filename, "rb")

    # Extract the image information.
    fileSize = readInt(imgFile, 2)
    start = readInt(imgFile, 10)
    width = readInt(imgFile, 18)
    height = readInt(imgFile, 22)

    # Scan lines must occupy multiples of four bytes.
    scanlineSize = width * 3
    if scanlineSize % 4 == 0 :
        padding = 0
    else :
        padding = 4 - scanlineSize % 4

    # Make sure this is a valid image.
    if fileSize != (start + (scanlineSize + padding) * height) :
        exit("Not a 24-bit true color image file.")

    # Create the image window.
    imgWin = ImageWindow(width, height)

    # Load the image into the ImageWin.
    imgFile.seek(start) # Go to the start of the pixels.

    # The pixels are read starting with the bottom row.
    for row in range(height - 1, -1, -1) :
        for col in range(width) :
            theBytes = imgFile.read(3) # Read the pixel bytes.
            blue = theBytes[0]
            green = theBytes[1]
            red = theBytes[2]

            # Set the pixel in the image window.
            imgWin.setPixel(row, col, red, green, blue)

    # Skip the padding at the end of the row.
    imgFile.seek(padding, SEEK_CUR)

    # Close the image file and wait for the window to be closed.
    imgFile.close()
    imgWin.wait()

# Gets an integer from a binary file.
# @param imgFile the file
# @param offset the offset at which to read the integer
# @return the integer starting at the given offset
#
def readInt(imgFile, offset):
    # Move the file pointer to the given byte within the file.
    imgFile.seek(offset)

    # Read the 4 individual bytes and build an integer.
    theBytes = imgFile.read(4)
    result = 0
    base = 1
    for i in range(4):
        result = result + theBytes[i] * base
        base = base * 256

    return result

# Start the program.
main()
```

## 7.4.5 处理图像文件

> A file can be opened for both reading and writing.

Up to this point, we have opened files for either reading or writing. But a file can be opened for both reading and writing using the open function with a plus (+) character in the mode string:

```python
binFile = open(filename, "rb+")
```

By opening a file for both reading and writing, you can read data from a file, process or manipulate it, and write it back to the file, generally to the same location from which it was read. This is a common task when working with image files.

Digital image processing is the use of computer algorithms to manipulate digital images. Simple manipulations can be performed that only change or reconfigure the pixels comprising the image without regard to the actual pixel values. More complex manipulations can require the use of filters or algorithms that adjust or modify the actual pixel values. Digital image processing has a wide range of uses from digital photography to applications in data compression, computer graphics, computer vision and robotics.

![](img/750b92790cdabe8df976962ba8bc905d_397_0.png)

![](img/750b92790cdabe8df976962ba8bc905d_397_1.png)

### 图4 一幅图像及其负片

We can apply a simple filter to a digital image that replaces an image with its negative. That is, turning white pixels to black, cyan to red, and so on. The result is a negative image of the kind that old-fashioned film cameras used to produce (see Figure 4).

To create the negative of a BMP image, you must extract the blue/green/red component values for each pixel

```python
theBytes = imgFile.read(3)
blue = theBytes[0]
green = theBytes[1]
red = theBytes[2]
```

and adjust the values using the equations:

```python
newBlue = 255 - blue
newGreen = 255 - green
newRed = 255 - red
```

After the pixels have been adjusted, the new values have to be written back to the file at the same location from which they were read

```python
imgFile.seek(-3, SEEK_CUR) # Go back 3 bytes to the start of the pixel.
imgFile.write(bytes([newBlue, newGreen, newRed]))
```

The complete program that processes a BMP image to convert the image to its negative follows. Exercises P7.24 and P7.25 ask you to produce more interesting effects.

### ch07/imageproc.py

```python
##
# This program processes a digital image by creating a negative of a BMP image.
#
from os import SEEK_CUR
def main() :
    filename = input("Please enter the file name: ")
    # Open as a binary file for reading and writing.
    imgFile = open(filename, "rb+")
    # Extract the image information.
    fileSize = readInt(imgFile, 2)
    start = readInt(imgFile, 10)
    width = readInt(imgFile, 18)
    height = readInt(imgFile, 22)
    # Scan lines must occupy multiples of four bytes.
    scanlineSize = width * 3
    if scanlineSize % 4 == 0 :
        padding = 0
    else :
        padding = 4 - scanlineSize % 4
    # Make sure this is a valid image.
    if fileSize != (start + (scanlineSize + padding) * height) :
        exit("Not a 24-bit true color image file.")
    # Move to the first pixel in the image.
    imgFile.seek(start)
```

