# About the Plug-in

This plug-in requires a hexadecimal string to be passed to it, and it then returns that number in decimal. It requires this argument:

+   • n A string containing a hexadecimal number

# Variables, Arrays, and Functions

| parseInt() | JavaScript function to convert a string to a number |

# How It Works

This plug-in uses the JavaScript function parseInt() to convert a hexadecimal string to a decimal number. It does this because the second parameter passed to it is 16. If the second number were 8, for example, it would try to convert from an octal number, and so on.

# How To Use It

Pass the HexDec() function any string containing a hexadecimal number and it will return decimal number, like this:

```
alert("The hexadecimal number FFFF in decimal is " +
HexDec("FFFF"));
```

In this instance the hexadecimal number FFFF is converted to 65,535 in decimal, and the result is displayed using a call to the JavaScript alert() function.

# The Plug-in

```
function HexDec(n)
{
    return(parseInt(n, 16))
}
```

# PLUG-IN 18 DecHex()

This plug-in takes a decimal number and turns it into a hexadecimal string, as shown in Figure 3-18.

# Figure 3-18 Converting a number from decimal to hexadecimal

![](bbox=[0.29, 0.73, 0.85, 0.93])