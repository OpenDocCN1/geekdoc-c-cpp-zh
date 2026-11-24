```
OBJ

PST : "Parallax Serial Terminal" ' Serial communication object
PUB Go | states

pst.Start(115200) ' Start Parallax Serial Terminal

repeat
  states := ina[18, 16]
  pst.Str(String(pstHM, "ina[18,16] = %x"))
  pst.Bin(states, 3) ' Display 3 binary digits
  case states ' Evaluate case by case
    %100, %111: TopButton ' Method calls for buttons
    %010, %011: MiddleButton
    %001 : BottomButton
    other : ' Otherwise, clear line
      pst.Newline
      pst.ClearEnd

  waitcnt(clkfreq/20 + cnt) ' Wait 1/20 second
```

```
PUB TopButton
pst.Str(String(pst#NL, "Emergency, top button is pressed!", pst#CE))
```

```
PUB MiddleButton
pst.Str(String(pst#NL, "Warning, middle button is pressed!", pst#CE))
```

```
PUB BottomButton
pst.Str(String(pst#NL, "Note, bottom button is pressed.", pst#CE))
```

# MULTIPROCESSING EXAMPLE

With objects that take care of the multiprocessing grunt work, multicore application code becomes exceedingly simple. Consider P16 Multiprocessing Example.spin. If it weren't for the convention that a call to an object's Start methods results in one or more launched cogs, it would be difficult to tell that this program is making use of three cogs. The top object executes in one cog, and both the PST Debug LITE and Timestamp objects have code that other cogs execute. Since the two building block objects have methods that take care of information exchanges with the code running in the other cogs, P16 Multiprocessing Example.spin just looks like it's a single loop that makes a few method calls.

```
" P16 Multiprocessing Example.spin
```

```
CON

_clkmode = xtall + pll16x ' Crystal and PLL settings.
_xinfreq = 5_000_000 ' 5 MHz crystal x 16 = 80 MHz
```