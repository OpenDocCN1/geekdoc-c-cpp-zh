
![](img/f49ac5502ff0e4268887508723e34748_83_0.png)

![](img/f49ac5502ff0e4268887508723e34748_83_1.png)

**Figure 3-8** Serial communication with and without the external crystal settings.

This will change the baud rate the Parallax Serial Terminal uses from 115200 bps to 9600 bps.

- Change the Parallax Serial Terminal's Baud Rate drop-down menu to 9600 bps.
- Load the program into the Propeller chip, and remember to click the Parallax Serial Terminal's Enable button as soon as the Propeller Tool's Communication window displays the Loading... message.
- ✓ Verify that the Parallax Serial Terminal displays the “Convert decimal to hexadecimal...” message.
- ✓ Comment the _clkmode and _xinfreq system clock directives by placing an apostrophe to the left of each one.

This will make the Propeller Tool software’s Spin compiler ignore these directives and instead use the default internal RCFAST clock settings.

- ✓ Use the Propeller Tool software to load the modified program (with a clock configuration bug that throws off the serial communication signal timing) into the Propeller.

While running the modified program, the Parallax Serial Terminal will probably display garbled messages similar to those on the right side of Fig. 3-8. To fix the bug, uncomment the _clkmode and _xinfreq system clock directives and load the corrected program back into the Propeller chip.

```
' Test Missing Clock Settings.spin

CON
  ' *** Comment these two declarations to create the timing bug.
  _clkmode = xtal1 + pll16x   ' Crystal and PLL settings
  _xinfreq = 5_000_000        ' 5 MHz crystal x 16 = 80 MHz

OBJ
  pst : "Parallax Serial Terminal"  ' Serial communication object

PUB go | value
  pst.Start(9600)                   ' Start Parallax Serial Terminal cog

  '-------------------------------- Replace the code below with your test code ------------------------------------

  pst.Str(String("Convert Decimal to Hexadecimal...")) ' Heading
  repeat
    pst.Chars(pst.NL, 2)             ' Carriage returns
    ' Prompt user to enter value
    pst.Str(String("Enter decimal value: "))
    value := pst.DecIn               ' Get value
    ' Announce output
    pst.Str(String(pst#NL,"Your value in hexadecimal is: "))
    ' Display hexadecimal value
    pst.Hex(value, 8)
```

## Incorrect Loop Interval Code

Incorrect Loop Interval spin has the correct clock settings, but its timing is not yet precise because there is still a bug in the way the repeat loop is written. The repeat loop currently delays for one-quarter of a second, inverts the state of the I/O pin, and repeats the loop again. The loop is going slower than 4 Hz because the repeat and !outa[5] commands both take time to execute and there's nothing in the loop that compensates for it. Furthermore, adding more commands to the loop would cause it to take even longer to repeat.

```
' Incorrect Loop Interval.spin

CON
  _clkmode = xtal1 + pll16x       ' Crystal and PLL settings
  _xinfreq = 5_000_000            ' 5 MHz crystal x 16 = 80 MHz

VAR
  long stack[10]                  ' Stack for cog executing Blinker

PUB Go
  cognew(Blinker (5, clkfreq/4), @stack) ' Blinker method to new cog

PUB Blinker(pin, delay)           ' Blink light method
  dira[pin] := 1                  ' Set I/O pin to output
  repeat
    waitcnt(delay + cnt)          ' Delay 1/4 s
    !outa[pin]                    ' Invert I/O pin output state
```

Correct Loop Interval.spin shows a simple modification that keeps loop timing precise. The command t := cnt just before the Blinker method's repeat loop copies the current number of clock ticks stored in the cnt register to the variable t. Then, every time through the loop, the command waitcnt (t += delay) adds the number of clock ticks in delay to t, and then waits until the cnt register catches up. These synchronized delays were first introduced in Chap. 2.

```
' Correct Loop Interval.spin

CON
  _clkmode = xtal1 + pll16x       ' Crystal and PLL settings
  _xinfreq = 5_000_000            ' 5 MHz crystal x 16 = 80 MHz

VAR
  long stack[10]                  ' Stack for cog executing Blinker

PUB Go
  cognew(Blinker (5, clkfreq/4), @stack) ' Blinker method -> new cog

PUB Blinker (pin, delay) | t ' Blink light method
  t := cnt ' Get current cnt register value
  dira[pin] := 1 ' Set I/O pin to output
  repeat ' Repeat loop
    waitcnt(t += delay) ' Synchronized delay
    !outa[pin] ' Invert I/O pin output state
```

The clkfreq register stores the number of clock ticks in 1 s, and, in the case of Correct Loop Interval.spin, that's 80,000,000 since the system clock is configured to run at 80 MHz. When the cognew command launches the Blinker method into a new cog, the Blinker method call passes 5 to the Blinker method's pin parameter and clkfreq/4 to its delay parameter. In this case, the delay parameter receives the result of clkfreq/4, which is 80,000,000/4 = 20,000,000. Next, the command t := cnt copies the current clock tick count stored by the cnt register into the Blinker method's local variable t.

Let's assume that when the code gets to t := cnt that the cnt register holds the value 600,000,025. After the I/O pin assignment, the code enters the repeat loop, and then waitcnt(t += delay) waits for the cnt register, which increments with every clock tick, to accumulate to 620,000,025. The value that the waitcnt command waits for is t += delay, which is equivalent to t := t + delay. Since t stores 600,000,025 and delay stores 20,000,000, the result of t += delay stored in t is 620,000,025. Then the waitcnt command waits for the cnt register to accumulate to that value before allowing the cog to continue executing code. Next time through the loop, t += delay adds another 20,000,000 to t, so the waitcnt command waits for the cnt register to get to 640,000,025. The third time through the loop, the waitcnt command waits for 660,000,025, and the fourth time through it waits for 680,000,025, and so on. Each time through the loop, the waitcnt command waits for 20,000,000 ticks, which is the number of clock ticks in quarter-seconds. So long as the rest of the commands in the loop take less than one-quarter of a second to execute, it doesn't matter how long they take because the waitcnt command uses the t variable, which accumulates by the number of clock ticks in a quarter of a second each time through the loop.

### Code that Missed the Waitcnt Boat

Continuing from the previous example, now the cog executing the Blinker method is repeating the loop with a precise timing interval of every 20,000,000 clock ticks. If the commands in the loop take longer than 20,000,000 clock ticks to execute, the waitcnt command will just keep waiting until the cnt register eventually rolls over and gets back around to the target value. Since the cnt register is 32 bits, it rolls over every 2^32 clock ticks. That's 4,294,967,296 clock ticks, which takes about 53.7 s when the Propeller's system clock is running at 80 MHz.

The symptoms of this bug seem drastic because the cog appears to stop responding, only to pick up where it left off almost 54 s later!

Delay Beyond Interval.spin has a bug that can easily miss the waitcnt boat. Let's say the pushbutton in Fig. 3-9 is supposed to control a second indicator light connected to P6. The nested repeat while (ina[21]==1) loop prevents the outer loop from repeating until the pushbutton connected to P21 is released. A brief tap on the pushbutton immediately after the LED changes state won't cause the cog to miss the waitcnt boat, but if you are still pressing the button one quarter of a second later, the P5 LED will stop flashing and the cog will appear to stop responding because its waitcnt command is waiting for a time that has already passed. Although the P5 LED will start blinking again within 54 s, which proves that the cog is still functioning, it's definitely a coding error that needs to be fixed.

```
' Delay Beyond Interval.spin

' This code has a bug that causes the cog to stop executing
' code for almost 54 seconds when the button connected to
' P21 is still pressed when the LED changes state.

CON
  _clkmode = xtal1 + pll16x        ' Crystal and PLL settings
  _xinfreq = 5_000_000             ' 5 MHz crystal x 16 = 80 MHz

VAR
  long stack[10]                   ' Stack for cog executing Blinker
```

![](img/f49ac5502ff0e4268887508723e34748_87_0.png)

Figure 3-9 Test circuit.
