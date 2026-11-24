com/PCMProp/Chapter_03/Source/. As mentioned earlier, the latest version of ViewPort is available for a 30-day free trial from www.parallax.com.

The ViewPort software communicates with the Propeller through an object named conduit that launches a variable monitoring and communication process into another cog. For debugging, the conduit object has to be configured by the top level object's Spin code to work with the ViewPort debugger. The spin files that will be debugged also have to be placed in the same directory with certain objects that are packaged with the ViewPort installation. Below is a list of general steps for preparing a .spin application for debugging with ViewPort:

+   - Copy objects into C:\Program Files\ViewPort...\mycode.
+   - Open the top object with ViewPort by clicking the code tab and then using File → Open to find the file.
+   - Remove any object that might try to communicate with the PC through the Propeller chip's programming connection (for example, Parallax Serial Terminal or PST Debug LITE).
+   - For debugging, make sure the Propeller's system clock is set to 80 MHz.
+   - Declare the conduit object, typically by adding vp "conduit" to the OBJ block.
+   - Call the conduit object's config method and pass it a list of the variable names.
+   - Pass the start and end addresses of the contiguous list of variables that you want to be able to monitor and update to the ViewPort object's share method. The variable names passed to the config method must correspond with these variables.

Test Timestamp Object with ViewPort.spin started out as the program in the previous example: Test Timestamp Object.spin. With the modifications just discussed, it's now ready for ViewPort debugging. The call to the conduit object's config method sends a list of variable names: "var:minutes,seconds,milliseconds". The code also passes the addresses of the start and end variables in the list with a call to vp.share, so ViewPort will monitor @minutes through @milliseconds. Make sure to keep the names in the config method call the same as the names of the variables in your code. This will ensure that you can use all of ViewPort's debugging features with those variables.

```
' Test Timestamp Object with ViewPort.spin
' Check minutes, seconds, and milliseconds in code tab's Watch
' windowpane and signal timing in the dso tab's Oscilloscope.
```

# CON

```
_clkmode = xtall + pll16x           ' Crystal and PLL settings
_xinfreq = 5_000_000                ' 5 MHz x 16 = 80 MHz
```

# OBJ

```
vp : "conduit"                      ' ViewPort conduit object
time : "TimeStamp Object"           ' TimeStamp object
```