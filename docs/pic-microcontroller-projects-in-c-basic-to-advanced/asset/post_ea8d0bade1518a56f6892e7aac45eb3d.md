
## Operation of the GLCD

The internal operation of the GLCD and the KS0108 controller is very complex and beyond the scope of this book. Most high-level microcontroller compiler developers provide libraries for using these displays in their programming languages. In this project, only the basic information required before using the GLCD library is given.

Figure 7.91 shows the structure of the GLCD as far as programming the display is concerned. The 128 x 64 pixel display is logically split into two halves. There are two controllers: controller A controlling the left half of the display and controller B controlling the right half, where the two controllers are addressed independently. Each half of the display consists of 8 pages where each page is 8 bits high and 8 bytes (64 bits) wide. Thus, each half consists of 64 x 64 bits. Text is written to the pages of the display. Thus, a total of 16 characters across can be written for a given page on both halves of the display. Considering that there are 8 pages, a total of 128 characters can be written on the display.

The origin of the display is the top left hand corner (Figure 7.92). The X-direction extends toward the right, and Y-direction extends toward the bottom of the display. In the X-direction, the pixels range from 0 to 127, while in the Y-direction the pixels range from 0 to 63. Coordinate (127, 63) is at the bottom right-hand corner of the display.

![](img/1211a917271e756b4192a7e17be95088_480_0.png)

![](img/1211a917271e756b4192a7e17be95088_481_0.png)

## mikroC Pro for PIC GLCD Library Functions

mikroC Pro for PIC language supports the 128 x 64 pixel GLCDs and provides a large library of functions for the development of GLCD-based projects. In actual fact there are libraries for several different types of GLCDs. In this section, we shall be looking at the commonly used library functions provided for the 128 x 64 GLCDs, working with the KS0108 controller.

### Glcd_Init

This function initializes the GLCD module. The GLCD control and data lines can be configured by the user, but the eight data lines must be on a single port. Before this function is called, the interface between the GLCD and the microcontroller must be defined using `sbit` type statements of the following format. In the following example, it is assumed that the GLCD data lines are connected to PORTD, and in addition, the CS1, CS2, RS, RW, EN, and RST lines are connected to PORTB:

```
// GLCD pinout settings
char GLCD_DataPort at PORTD;

sbit GLCD_CS1 at RB0_bit;
sbit GLCD_CS2 at RB1_bit;
sbit GLCD_RS at RB2_bit;
sbit GLCD_RW at RB3_bit;
sbit GLCD_EN at RB4_bit;
sbit GLCD_RST at RB5_bit;

sbit GLCD_CS1_Direction at TRISB0_bit;
sbit GLCD_CS2_Direction at TRISB1_bit;
sbit GLCD_RS_Direction at TRISB2_bit;
sbit GLCD_RW_Direction at TRISB3_bit;
sbit GLCD_EN_Direction at TRISB4_bit;
sbit GLCD_RST_Direction at TRISB5_bit;

Example Call: Glcd_Init();
```

### Glcd_Set_Side

This function selects the GLCD side based on the argument, which is the x coordinate. Values from 0 to 63 specify the left side of the display, while values from 64 to 127 specify the right side.

```
Example Call: Glcd_Set_Side(0); // Select left hand side of display
```

### Glcd_Set_X

This function sets the x-axis position from the left border of the GLCD within the selected display side.

```
Example Call: Glcd_Set_X(10); // Set position to pixel 10
```

### Glcd_Set_Page

This function selects a page of the GLCD. The argument to the function is the page number between 0 and 7.

```
Example Call: Glcd_Set_Page(2); // Select Page 2
```

### Glcd_Write_Data

This function writes 1 byte to the current location on the GLCD memory and moves to the next location. The GLCD side and page number should be set before calling this function.

```
Example Call: Glcd_Write_Data(MyData);
```

### Glcd_Fill

This function fills the GLCD memory with the specified byte pattern, where the pattern is passed as an argument to the function.

```
Example Call: Glcd_Fill(0); // Clears the screen
```

### Glcd_Dot

This function draws a dot on the GLCD at coordinates x_pos, y_pos. The x and y coordinates and the color of the dot are passed as arguments. Valid x coordinates are 0–127, valid y coordinates are 0–63, and valid colors are 0–2, where 0 clears the dot, 1 places a dot, and 2 inverts the dot.

```
Example Call: Glcd_Dot(0, 10, 1); // Place a dot at x = 0, y = 10
```

### Glcd_Line

This function draws a line on the GLCD. The arguments passed to the function are

- x_start: x coordinate of the line starting position (0 to 127)
- y_start: y coordinate of the line starting position (0 to 63)
- x_end: x coordinate of the line ending position (0 to 127)
- y_end: y coordinate of the line ending position (0 to 63)
- colour: The colour value between 0 and 2. 0 is white, 1 is black, and 2 inverts each dot.

```
Example Call: Glcd_Line(0, 0, 5, 10, 1); // Draw a line from (0,0) to (5,10)
```

### Glcd_V_Line

This function draws a vertical line on the GLCD. The arguments passed to the function are

- y_start: y coordinate of the line starting position (0 to 63)
- y_end: y coordinate of the line ending position (0 to 63)
- x_pos: x coordinate of the vertical line (0 to 127)
- colour: The colour value between 0 and 2. 0 is white, 1 is black, and 2 inverts each dot.

```
Example Call: Glcd_V_Line(4, 10, 5, 1); // Draw a line from (5,4) to (5,10)
```

### Glcd_H_Line

This function draws a horizontal line on the GLCD. The arguments passed to the function are

- x_start: x coordinate of the line starting position (0 to 127)
- x_end: x coordinate of the line ending position (0 to 127)
- y_pos: y coordinate of the horizontal line (0 to 63)
- colour: The colour value between 0 and 2. 0 is white, 1 is black, and 2 inverts each dot.

```
Example Call: Glcd_H_Line(15, 55, 25, 1); // Draw a line from (15,25) to (55,25)
```

### Glcd_Rectangle

This function draws a rectangle on the GLCD. The arguments passed to the function are

- x_upper_left: x coordinate of the upper left corner of rectangle (0 to 127)
- y_upper_left: y coordinate of the upper left corner of rectangle (0 to 63)
- x_bottom_right: x coordinate of the lower right corner of rectangle (0 to 127)
- y_bottom_right: y coordinate of the lower right corner of rectangle (0 to 63)
- colour: The colour value between 0 and 2. 0 is white, 1 is black, and 2 inverts each dot.

```
Example Call: Glcd_Rectangle(5, 5, 10, 10); // Draw rectangle between (5,5) and (10,10)
```

### Glcd_Rectangle_Round_Edges

This function draws a rounded-edge rectangle on the GLCD. The arguments passed to the function are:

- x_upper_left: x coordinate of the upper left corner of rectangle (0 to 127)
- y_upper_left: y coordinate of the upper left corner of rectangle (0 to 63)
- x_bottom_right: x coordinate of the lower right corner of rectangle (0 to 127)
- y_bottom_right: y coordinate of the lower right corner of rectangle (0 to 63)
- round radius: radius of the rounded edge
- colour: The colour value between 0 and 2. 0 is white, 1 is black, and 2 inverts each dot.

```
Example Call: Glcd_Rectangle_Round_Edges(5, 5, 10, 15, 1); // Draw rectangle between (5,5) and (10,15) with edge radius 1
```

### Glcd_Rectangle_Round_Edges_Fill

This function draws a filled rounded edge rectangle on the GLCD with color. The arguments passed to the function are:

- x_upper_left: x coordinate of the upper left corner of rectangle (0 to 127)
- y_upper_left: y coordinate of the upper left corner of rectangle (0 to 63)
- x_bottom_right: x coordinate of the lower right corner of rectangle (0 to 127)
- y_bottom_right: y coordinate of the lower right corner of rectangle (0 to 63)
- round radius: radius of the rounded edge
- colour: colour of the rectangle border. The colour value is between 0 and 2. 0 is white, 1 is black, and 2 inverts each dot.

```
Example Call: Glcd_Rectangle_Round_Edges_Fill(5, 5, 10, 10, 15, 1); // Draw rectangle between (5,5) and (10,10) with edge radius 15
```

### Glcd_Box

This function draws a box on the GLCD. The arguments passed to the function are:

- x_upper_left: x coordinate of the upper left corner of box (0 to 127)
- y_upper_left: y coordinate of the upper left corner of box (0 to 63)
- x_bottom_right: x coordinate of the lower right corner of box (0 to 127)
- y_bottom_right: y coordinate of the lower right corner of box (0 to 63)
- colour: colour of the box fill. The colour value is between 0 and 2. 0 is white, 1 is black, 2 inverts each dot.

```
Example Call: Glcd_Box(5, 15, 20, 30, 1); // Draw box between (5,15) and (20,30)
```
