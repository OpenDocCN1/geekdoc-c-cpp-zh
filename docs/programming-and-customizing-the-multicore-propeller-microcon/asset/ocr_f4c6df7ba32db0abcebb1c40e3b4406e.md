```
long delay       ' Delay variable
OBJ              ' Object declarations
  post : "Parallax Serial Terminal"   ' Parallax Serial Terminal.spin
  blink : "Building Block"            ' Building Block.spin object
PUB Go           ' Go method
  post.Start(115200)                  ' Start Parallax Serial Terminal cog
  delay := clkfreq/4                  ' Initialize delay variable
  blink.Start(5, #delay)              ' Call start method, P5 blink 2 Hz
repeat           ' Repeat loop
  post.Str(String("Enter delay ms: ")) ' User prompt
  delay := post.Dec * (clkfreq/1000)  ' User input -> delay var
```

Building Block.spin has a Start method with a cognew command to launch its Blinker method, passing along the pin and delayfdr parameters. Each time through the Blinker method's repeat loop, it uses delayfdr to fetch the current value of Top File's delay variable. Since delayfdr stores the address of the application object's delay variable, the expression long[delayfdr] returns the value stored at that location in main memory. So, instead of waitcnt(++delay), the Blinker method's repeat loop uses waitcnt(++long[delayfdr]). If # had been omitted from #delay in Top File.spin's Start method call, Blinker would have received and attempted to use the value 20,000,000 for the address of the Top File object's delay variable and any update the Top File object makes to the value of its delay variable would go unnoticed, as Blinker executed its repeat loop in another cog.

```
" Building Block.spin
VAR              ' Variable declarations
  long stack[20], cog   ' Stack array & cog variable
PUB Start(pin, delayfdr) : success   '(Start blinking process in a new cog.
Parameters:
  pin - I/O pin number to send the high/low signal
  delayfdr - Address of the long variable that stores the delay
Returns: - zero if failed to start or nonzero if it succeeds)
' Launch process into new cog and return nonzero if successful
success := (cog := cognew(blinker(pin, delayfdr), @stack) + 1)
```