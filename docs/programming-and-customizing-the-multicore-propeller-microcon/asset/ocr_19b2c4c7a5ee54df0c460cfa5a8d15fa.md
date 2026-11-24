Looking at the end-device's code, data communications with the XBee is now through the XBee_Object. This is an object I wrote for easing some data communication and configuration issues. It uses FullDuplexSerial but greatly extends it.

Tip: The "XBee_Object" can be downloaded from Parallax's Object Exchange (http://obex.parallax.com). If you have previously downloaded it, be sure it is version 2 or higher. It is also included in the book's distributed files.

XB_AT_Init initialized the XBee to AT mode, allowing for short guard times (using ATGT), so instead of six seconds to modify a configuration, it can be done quickly in code. XB_AT_ConfigVal allows passing an AT command and a value to set configurations, such as the DL and MY addresses. The underlying code switches the XBee to command mode, sends data, and exits using the short guard times.

```
" Enable XBee for fast configuration changes
XB_AT_Init

" Set MY and DL (destination) address.
XB_AT_ConfigVal (string ("ATMY"), MY_Addr)
XB_AT_ConfigVal (string ("ATDL"), DL_Addr)
```

In the ProcessData method, XB.rx is used to tell the Propeller to wait for one character or byte of data. It then tests this character to determine what set of actions to take:

```
dataIn = XB.rx
Case dataIn
  "p":
    range := Ping.Millimeters(PING_Pin)   ' p = PING distance
                                          ' Read PING in mm
    XB.dec(range)                         ' Send range as ASCII decimal value
    XB.cr                                 ' End decimal string with CR

  "c":
    theta := HM55B.theta                  ' c = Compass
    XB.dec(theta)                         ' Read Compass
                                          ' Send theta of bearing as decimal
    XB.cr                                 ' End with carriage return

  "i":
    IO := XB.rxDecTime(timeout)           ' i = I/O control
    state := XB.rxDecTime(timeout)        ' Accept IO number w/timeout
                                          ' Accept state (1/0) w/timeout
    if state <> -1
      dira[IO]~~                          ' Set direction of pin
      outa[IO] := state                   ' Set state of pin
      XB.dec(outa[IO])                    ' Send state back for verification
      XB.cr                               ' End decimal string with CR
```

If p, send back the decimal value of the range finder.

If c, send back the decimal value of the compass bearing.