12. Put a JPEG file in your Current Folder and use imread to load it into a matrix. Calculate and print the mean separately of the red, green, and blue components in the matrix and also the standard deviation for each.

13. Some image acquisition systems are not very accurate, and the result is noisy images. To see this effect, put a JPEG file in your Current Folder and use imread to load it. Then, create a new image matrix by randomly adding or subtracting a value n to every element in this matrix. Experiment with different values of n. Create a script that will use subplot to display both images side by side, using imshow instead of image.

14. The dynamic range of an image is the range of colors in the image (the minimum value to the maximum value). Put a JPEG file into your Current Folder. Read the image into a matrix. Use the built-in functions min and max to determine the dynamic range, and print the range. Note that if the image is a true color image, the matrix will be 3D; thus, it will be necessary to nest the functions three times to get the overall minimum and maximum values.

15. A part of an image is represented by an n x n matrix. After performing data compression and then data reconstruction techniques, the resulting matrix has values that are close to but not exactly equal to the original matrix. For example, the following are 4 x 4 matrix variable orig_im represents a small part of a true color image, and fin_im represents the matrix after it has undergone data compression and then reconstruction.

```
orig_im =
156   44   129   87
18   158   118  102
80   62   138   78
155  150   241  105

fin_im =
153   43   130   92
16   152   118  102
73   66   143   75
152  155   247  114
```

Write a script that will simulate this by creating a square matrix of random integers, each in the range from 0 to 255. It will then modify this to create the new matrix by randomly adding or subtracting a random number (in a relatively small range, say 0 to 10) from every element in the original matrix. Then, calculate the average difference between the two matrices.

16. Put a JPEG file into your Current Folder. Type in the following script, using your own JPEG filename.

```
I1 = imread('xxx.jpg');
[r c h] = size(I1);
Inew(:,:,:) = I1(:,c:-1:1,:);
figure(1)
subplot(2,1,1)
image(I1);
subplot(2,1,2)
image(Inew);
```