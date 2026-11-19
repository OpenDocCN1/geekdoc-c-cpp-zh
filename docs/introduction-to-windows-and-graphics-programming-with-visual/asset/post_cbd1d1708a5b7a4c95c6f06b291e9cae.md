
now appear just like variable declarations in lines 31 and 32. In lines 35 and 36 these objects are specifically defined by using the DefineRectangle function. The rest of the program displays the specifications for each rectangle, the area and also the perimeter. The new function called ShowPerim has been declared in line 12. It is prototyped in lines 25–28 and calculates and displays rectangle perimeters. It is applied in lines 39 and 43 of main(). Notice that the declaration of the member variables at line 06 makes use of the default private status for data members and does not specifically define their status. Finally, note that all of the member functions have been declared as public. Since we have planned to access each of these functions from main(), this can only be done if they are public.

As you enter the folder Chap32_RectanglesEC and build and execute this project, you should expect the results to appear very much as in Figure 3.1 with the addition of the perimeter information.

## 3.3 Using Separate Files

In developing larger programs it is common to use separate files to provide a modular organization of the program code. One way of facilitating this with C++ classes is to move the class declarations and member function prototypes to a separate file. To illustrate this, we take our current rectangles example program and rearrange it to have separate files. This new arrangement is now contained in the folder Chap33_RectanglesSF, where the header file RectanglesSF.h has been used for the class CRectangles. Header files such as this may be created within a Visual C++ project by clicking on File > Add New Item. When the Add New Item window appears (similar to Figure 1.5), “Visual C++” should be highlighted on the left side of the window and “Header File (.h)” on the right side. The desired file name (in this case, RectanglesSF) may then be entered without an extension (since “.h” is assumed) followed by clicking on the Add button. The Add New Item window then closes, and space for the new file appears in the Edit window of Visual Studio so text can then be typed into the file (or cut and pasted).

Table 3.3 Listing of RectanglesSF.h

```
01 /* This is the header file RectanglesSF.h */
02 #include <stdio.h>
03 #include "conio.h"
04 class CRectangles
05 {
06 double m_length, m_width;
07 public:
08 CRectangles() {}
09 DefineRectangle(double l, double w) {
10 m_length = l;
11 m_width = w;
12 }
13 ShowSpecs() {
14 printf("\n\n\n This Rectangle has length = %8.2f", m_length);
15 printf("\n and width = %8.2f\n", m_width);
16 }
17 ShowArea() {
18 double area;
19 area = m_length*m_width;
20 printf("\n Rectangle Area = %8.2f \n",area);
21 }
22 ShowPerim() {
23 double perim;
24 perim = 2*m_length+2*m_width;
25 printf("\n Rectangle Perimeter = %8.2f \n",perim);
26 }
27 };
```

Our RectanglesSF.h file is shown in Table 3.3. Notice that it begins with the “includes” for stdio.h and conio.h at lines 02 and 03. The full class declaration including function prototypes is then made in lines 04–23. The final bracket and the concluding semicolon for the class declaration are on line 23.

The program file RectanglesSF.cpp is shown in Table 3.4 and now contains only the most significant program code using primarily the member functions of the Rectangles class. Note that it begins with an “include” statement at line 02 to associate the header file with the program file. The function main() is then contained within lines 03–17 and is very much the same as main() in Section 3.2 above.

We’ll now use this RectanglesSF project to consider a few features of the Visual C++ development environment for exploring and manipulating project coding. Load the project contained in Chap33_RectanglesSF into Visual C++ by double clicking on the file RectanglesSF.sln. After it is loaded, click on the Solution Explorer tab or View > Solution Explorer to place the Solution Explorer in the workspace area. You should see a folder symbol with the label "RectanglesSF" and a ">" symbol in front of it. Clicking on the ">" allows you to see the available files, including source files, header files and resource files. You should also see ">" symbols on the folders. Clicking on each of the ">" symbols exposes a label for the RectanglesSF.cpp file under Source and RectanglesSF.h under Header. No files will be found under Resource for this program. Files under "External Dependencies" have been automatically included by the development environment. For each of files shown, double clicking on a specific file label will bring the individual file into the Edit window ready for viewing and editing. The Solution Explorer window is shown to the left of Figure 3.2 in unlocked form.

If you now click on the "Class View" tab or View > Class View you will find the Class View window in the workspace area. You should see a “RectanglesSF” label as well as the standard label for “Global Functions and Variables” — click on that label to see what appears. Now, if you click on the label for CRectangles you should see all of the class members, both member variables and member functions appear in the lower portion of the Class View window as you can see on the right of Figure 3.2. Notice that “lock symbols” appear on the private member variables to indicate their status. Also note that double clicking on any of the member functions or variables will move the cursor in the Edit window to the line of code displaying the declaration of the data member or the definition of the member function that you clicked. If necessary, a change of file will also be made in the Edit window to bring up the appropriate program line. Clicking on member functions and variables in the Class View window provides a very convenient tool to view and edit code in more complex projects.

When you build and execute RectanglesSF, the resulting display window should appear as in Figure 3.3.

![](img/38091df2d0fa8b61e4b8117934be7c84_101_0.png)

Figure 3.2 Solution Explorer and Class View Windows for RectanglesSF

![](img/38091df2d0fa8b61e4b8117934be7c84_102_0.png)

Figure 3.3 The RectanglesSF Display after Execution

### 3.3.1 Another arrangement with separate files

The project RectanglesSF discussed above showed the use of a header file to help organize an object-oriented program by separating class definitions and member functions from the file containing the program's function main(). The project contained in Chap34_RectanglesSF2 takes this idea one step further. Instead of using two files, three are used. The file RectanglesSF2.h contains the declaration of the class Rectangles without the member function prototypes. The function prototypes are described in Functions.cpp and only the function main() appears in the file RectanglesSF2.cpp.

Figure 3.4 shows the files contained in the RectanglesSF2 project. Notice that the files RectanglesSF2.h, Functions.cpp, and RectanglesSF2.cpp now appear in the project folder. Also note that the .sdf is clearly the largest and recall that it can be deleted if file space is an issue. It will be recreated when the project is opened again by Visual Studio. Of course, to explore the individual project files on your own, click on the RectanglesSF2.sln file to bring the project into the Visual Studio environment. Use the Solution Explorer window to look at the individual files. Use the Class View window to move through the class members — both the member functions and variables. Notice that right clicking on the member functions in Class View allows you to move to either the function declaration or the function definition. After you have compiled and executed this program, you should find that it operates much the same as the RectanglesSF program described above and that it has an output window nearly identical to Figure 3.3.

| Name | Size | Type |
| :--- | :--- | :--- |
| Functions.cpp | 1 KB | CPP File |
| RectanglesSF2.cpp | 1 KB | CPP File |
| RectanglesSF2.h | 1 KB | H File |
| RectanglesSF2.sdf | 1,920 KB | SQL Server Compact ... |
| RectanglesSF2.sln | 1 KB | Microsoft Visual Studi... |
| RectanglesSF2.v12.suo | 25 KB | Visual Studio Solution... |
| RectanglesSF2.vcxproj | 4 KB | VCXPROJ File |
| RectanglesSF2.vcxproj.filters | 2 KB | VC++ Project Filters F... |

Figure 3.4 Files in the Project RectanglesSF2
