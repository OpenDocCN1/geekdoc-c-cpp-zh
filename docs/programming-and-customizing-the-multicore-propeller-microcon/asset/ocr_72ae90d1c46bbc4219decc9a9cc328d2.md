FloatString. This object is a collection of useful methods for converting floating point values to their string representations, but it does not use any other cogs to make these conversions, so it does not have a Start method.

Each of these objects has documentation comments that explain how to use their methods.

+   - Load Test Float32.spin into the Propeller Tool software.
+   - Use Run → Compile Current → View Info F8 to compile the application.
+   - Use the upper-left Object View pane to open the Parallax Serial Terminal, Float32, and FloatString objects.
+   - Click the Documentation radio button to display each of the building block objects in documentation view.

The Parallax Serial Terminal and Float32 objects both have Start and Stop methods listed first in their Object Interface sections, which is visible in the Propeller Tool software's documentation view. This is your clue that each of these objects launches code into another cog and that your application code will have to call each of their Start methods before calling any of their other methods. If an object's Start method is optional, its documentation comments should state that, and if it doesn't, a call to the object's Start method is probably required for the object to do its job(s).

```
" Test Float32.spin

CON
  _clkmode = xtal1 + pll16x       ' Crystal and PLL settings
  _xinfreq = 5_000_000            ' 5 MHz crystal x 16 = 80 MHz

OBJ
  pst   : "Parallax Serial Terminal"  ' Serial communication object
  fp    : "Float32"                   ' Floating point object
  fs    : "FloatString"               ' Floating point string object

PUB Go | degrees, radians, cosine
  pst.Start(115200)                 ' Start Parallax Serial Terminal cog
  fp.Start                          ' Don't forget this!!!

  pst.Str(String("Calculate tangent...", pst#NL))
  repeat
    pst.Str(String(pst#NL,"Enter degrees: "))
    degrees := pst.DecIn            ' Get degrees
    ' Convert to floating point radians
    radians := fp.Radians(fp.FFloat(degrees))
    ' Calculate tangent.
```