```
```spin
'Subnet
write($900,$905,byte[subnet])
write($900,$906,byte[subnet+1])
write($900,$907,byte[subnet+2])
write($900,$908,byte[subnet+3])
```
```

```
```spin
'MAC
write($900,$909,byte[mac])
write($900,$90a,byte[mac+1])
write($900,$90b,byte[mac+2])
write($900,$90c,byte[mac+3])
write($900,$90d,byte[mac+4])
write($900,$90e,byte[mac+5])
```
```

```
```spin
'IP
write($900,$90f,byte[ip])
write($900,$910,byte[ip+1])
write($900,$911,byte[ip+2])
write($900,$912,byte[ip+3])
```
```

You can see that the method takes the four arguments to the init method, which are pointers to arrays, and writes their values to the corresponding register addresses of the W5100. Keep in mind that the arguments are array pointers and you would fill in the values on the arrays in your application before calling this method. Also, you need to make sure that the arrays are byte arrays, not the default 32-bit arrays. An example of calling this method from your application might look like the following from the SimpleTCPClient program that is included in the Chapter_08/Source/SimpleTCPClient/Spin/ directory.

```
```spin
VARR
  byte dip[4]
  byte subnet[4]
  byte ip[4]
  byte gateway[4]
  byte mac[8]
  byte buffer[256]
```
```

```
```spin
OBJ
  term : "tv_terminal_010.spin"   ' Instantiate the terminal object
  eth  : "W5100_drv_011.spin"    ' Instantiate the W5100 driver
```
```

```
```spin
PUB begin | size
  ' Start the tv terminal.
  term.start
```
```