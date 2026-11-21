# ## A.1 Header

The header of a C source file is shown below. Your company name and address can be on the first few lines, followed by a title describing the contents of the file. A copyright notice is included to give warning of the proprietary nature of the software.

```
/*
*****************************************************************************************
*
*               Company Name
*               Address
*
*
*   (c) Copyright 20xx, Company Name, City, State
*               All Rights Reserved
*
*
*
*   Filename      :
*   Programmer(s) :
*   Description   :
*****************************************************************************************
*/
/*$PAGE*/
```

The name of the file is supplied and is followed by the name of the programmer(s). The name of the programmer who created the file is given first. The last item in the header is a description of the contents of the file.

I like to dictate when page breaks occur in my listings if my code doesn't fit on a printed page. In fact, I like to find a logical spot such as after a comment block if both the comment block and the actual code don't fit on one page. For historical reasons, I insert the special comment /*$PAGE*/ followed by a form feed character (0x0C). I like to use the /*$PAGE*/ because it tells the reader where the page break occurs.

# ## A.2 Include Files

The header files needed for your project immediately follow the revision history section. You can either list only the header files required for the module or combine header files in a single header file as I do in a file called INCLUDES.H. I like to use an INCLUDES.H header file because it prevents you from having to remember which header file goes with which source file, especially when new modules are added. The only inconvenience is that it takes longer to compile each file.

```
/*
*****************************************************************************************
*                               INCLUDE FILES
*****************************************************************************************
*/
```