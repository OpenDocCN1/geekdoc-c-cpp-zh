```
>> clear
>> mat = zeros(2,2,3);
>> mat(1,1,1) = 65535;
>> mat(1,2,3) = 65535;
>> mat(2,1,2) = 65535;
>> mat = uint16(mat);
>> Image(mat)
```

In an RGB image matrix in which the numbers range from 0 to 1, the default type is double so it is not necessary to typecast the matrix variable. The following would also create the image seen in Figure 13.9.

```
>> clear
>> mat = zeros(2,2,3);
>> mat(1,1,1) = 1;
>> mat(1,2,3) = 1;
>> mat(2,1,2) = 1;
>> Image(mat)
```

The image function determines the type of the image matrix and adjusts the colors accordingly when displaying the image.

# PRACTICE 13.3

Create the 3 x 3 x (3) true color matrix shown in Figure 13.11 (the axes are defaults). Use the type uint8.

# 13.2.3 Image Files

Images that are stored in various formats, such as JPEG, TIFF, PNG, GIF, and BMP, can be manipulated in MATLAB. Built-in functions, such as imread and imwrite, read from and write to various image file formats. Some images are stored as unsigned 8-bit data (uint8), some as unsigned 16-bit (uint16), and some are stored as double.

![](bbox=[0.21, 0.7, 0.6, 0.95])

FIGURE 13.11 Create this true color matrix