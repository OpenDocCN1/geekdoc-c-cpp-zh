values up to that point are summed together to create a checksum value. The receiving unit will perform a summation itself, verifying against this value before using the data. If the packet is well formed, the XBee will accept this frame and transmit it. If not, it will be discarded.

Simple huh? Actually, it's not all that bad, but much more complex than just sending a string to be transmitted. Let's look at the Spin code that forms a packet when we send a string, such as XBee.API.Str(String("Hello!")).

From the XBee Object:

```
Pub API_Str (addy16,stringptr) | Length, chars, csum, ptr
(
    ' Transmit a string to a unit using API mode - 16 bit addressing
    XB.API_Str(2,string("Hello number 2")) ' Send data to address 16
    TX response of acknowledgement will be returned if frameID not 0
    XB.API_RX
    If XB.Status == = 0 '0 = Ack, 1 = No Ack

))

ptr := 0
dataSet[ptr++] := $7E
Length := strsize(stringptr) + 5 ' API Ident + FrameID + API TX cmd +
    ' AddrHigh + AddrLow + Options
dataSet[ptr++] := Length >> 8 ' Length MSB
dataSet[ptr++] := Length ' Length LSB
dataSet[ptr++] := $01 ' API Ident for 16-bit TX
dataSet[ptr++] := FrameID ' Frame ID
dataSet[ptr++] := addy16 >> 8 ' Dest Address MSB
dataSet[ptr++] := addy16 ' Dest Address LSB
dataSet[ptr++] := $00 ' Options '$01 = disable ack,
    ' $04 = Broadcast PAN ID
    ' Add string to packet
Repeat strsize(stringptr)
    dataSet[ptr++] := byte[stringptr++]
csum := $FF ' Calculate checksum
Repeat chars from 3 to ptr-1
    csum := csum - dataSet[chars]
dataSet[ptr] := csum

Repeat chars from 0 to ptr
    tx(dataSet[chars]) ' Send bytes to XBee
```

As you look through the code, you can see how all the individual bytes that make up a well-formed frame for transmission are combined into an array of bytes, the bytes are summed (actually subtracted from $FF one at a time) for the checksum, and the array of bytes is transmitted.

When the data is received by the XBee, the frame is checked. If in API mode, the frame shown in Fig. 5-17 is sent to the Propeller for processing. Based on the API