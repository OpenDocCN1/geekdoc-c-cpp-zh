
![](img/f49ac5502ff0e4268887508723e34748_235_0.png)

Figure 5-17 API packet for received string using 16-bit address. (Reprinted by permission of Digi International.)

identifier, the XBee Object can decide how to handle the frame data, and the top-level code can determine what to do with that type of frame data.

We won't go into the details, but again, specific bytes have specific meanings. In API mode, all this data is sent out to the Propeller. The XBee Object accepts the data and processes it accordingly using the RxPacketNow method. This method is actually private (`PRI`). The method called is API_RX or API_RxTime (ms), which looks for the start delimiter ($7E). Once found, execution is passed to RxDataNow to accept remaining data. Once accepted, the identifier is checked to determine the type of packet, which in the case of our received string, would be $81. Next the packet is parsed, pulling out the data and placing it into variables that can be accessed from the top-level code, such as XB.RxSSID to find out the value of RSSI for the packet, or XB.srcIDaddr to get the source address. Note that the data is actually accessible through XB.rxData—it is not the actual data, but a pointer to where the data string resides in memory.

Other methods can help us pull decimal data out. After receiving data, calling XB.ParseDEC(XB.rxData, 2) will pass the location of the string and pull out the second decimal value in the string (values can be separated by ASCII 13—CRs—or by commas).

In sending decimal values, an API_DEC does not exist. Numbers, unless sent as raw byte values, must be converted to a string and sent that way. The Numbers.spin object can aid in the conversion, such as sending the range in API mode:

```
XB.RPI_str(num.toStr(range,num#DEC))
```

But that's the only thing that could be sent, since once called, the string is transmitted in a frame. To keep our data together, another method is used to assemble a string (packet) manually before sending it. This will be demonstrated in the example coming up. In API mode, all data to be sent in one transmission must be assembled first.

**Note:** Both transmitter and receiver do not need to be in API mode. One side can be using transparent transmission and the receiver using API reception and vice versa. This makes our job a little easier.

## DATA ACQUISITION AND CONTROL USING API MODE

In this example, we will continue using the coordinator and end-device(s) hardware, but use API mode instead for data reception and transmission on the coordinator. The end devices have the ability to transmit at any time; while we have it on a delay, another option may be to use sleep mode for low power consumption and have it wake to transmit, or have it transmit only when some event takes place, such as a range being too close (someone is near!).

The end device will send a string for the values `range` and `theta` without being prompted. The receiver will accept the string in API mode and pull out the source address, RSSI level, and data. It will then send back strings to blink the LED on the end device.

- Open and modify the DL value in API_Mode_End.spin for each of your end devices. The value doesn't matter, as long as it is not more than 255 ($FF). We are sending only one byte to hold the address in our example. Note that the X-CTU software uses hexadecimal values when configuring as opposed to decimal.
- Download API_Mode_End.spin to your end device(s).
- Download API_Mode_Coor.spin to your coordinator.
- Open and monitor the coordinator's Terminal window.

The resulting data should be similar to that shown in Fig. 5-18.

![](img/f49ac5502ff0e4268887508723e34748_236_0.png)

Figure 5-18 Example of terminal data from API data at coordinator.

In the end-device's code, the method SendUpdates is running in a separate cog to allow GetData to monitor for incoming data continuously. This allows data to be sent or received independent of the timing. The XBee is not in API mode, and SendUpdates sends the string values for range, theta every two seconds as decimal strings, such as the characters "1", "0", and "5" for the value of 105—three bytes' worth of data for one value. The unit does this endlessly.

```
PUB SendUpdates | range, theta
  HMS55B.start(Enable, Clock, Data)
  XB.Delay(1000)
  repeat
    range := Ping.Millimeters(PING_Pin) ' Read range
    theta := HMS55B.theta ' Read Compass
    XB.dec(range) ' Send range as decimal value
    XB.tx(",") ' Send a comma to separate
    XB.dec(theta) ' Send bearing
    XB.Delay(2000) ' Wait 2 seconds and send again
```

**Caution:** The XBee only waits so long in assembling a packet for transmission. If the delay between data sent is too long (send some data, read a sensor and process new data, then send the new data), it may send it as two different frames. To increase the time it waits for more data, the RO (Packetization Timeout) value can be increased.

In the GetData method, the Propeller endlessly awaits data in one cog. Once received, if the byte is "i", it accepts the next two bytes and uses them for IO number and state to control an output pin. This is different from prior examples where we collected a decimal value.

```
dataIn := XB.rx ' Wait for incoming byte
if dataIn == "i" ' i = I/O control
  IO := XB.rx ' Accept IO number as byte value
  value := XB.rx ' Accept state (1/0) as byte value
  dira[IO]~~ ' Set direction of pin
  outa[IO] := value ' Set state of pin
```

Using bytes instead, the packet is always three bytes long. To control P20 to turn on, the structure would be

```
|| byte value 20 || byte value 1 ||
```

Instead of

```
|| string "20" (2 bytes or characters) || string "1" ||
```

By using bytes as values instead of decimal string, the packet size can be compressed. For values greater than 255 (maximum byte value), two bytes can be used and combined:

```
Value = byte1 << 8 + byte2
```

... where byte1 (MSB) is shifted over by eight bits and then added to byte2 (LSB). We used a similar technique in the RxPacketNow methods in the XBee object to assemble the 16-bit address from two received bytes.

In the coordinator's code, XB.AT_Config(string("ATAP 1")) shifts the XBee in API mode and the Propeller waits for an API packet to be received in ProcessFrame. If the Identifier (RxIdent) is $81, the packet is of the message variety, as opposed to a status or other type. The source address is accessed and displayed.

```
XB.API_Rx       ' Wait for API data
if XB.RxIdent = $81   ' If data identifier is a msg string
    PC.Str(string(13,"Data Received from address: "))
    PC.DEC (XB.srcAddr)
```

Since the actual message contained values separated by commas, the ParseDEC method is used to pull out and display the range and bearing. The signal strength, RSSI, is accessed and displayed.

```
PC.Str(string(13,"Ping Distance : "))
Range := XB.ParseDEC(XB.RxData,1)
PC.DEC(Range)
PC.Str(string(13,"Compass bearing : "))
theta := XB.ParseDEC(XB.RxData,2)
PC.DEC(theta)
PC.Str(string(13,"RF Signal strength: "))
PC.DEC(-XB.rxRSSI)   ' Display RSSI level
```

The ControlPin method is used to send data back to the end device. It is passed the address to send the packet to (the source address of the incoming packet), the IO pin number, and the state (0 or 1). In order to packetize the data, a new packet is constructed and then passed to be transmitted.

```
PUB ControlPin(destAddr, pin, state)
XB.API_NewPacket   ' Clean out packet of old data
XB.API_AddStr(string("i"))   ' Add an i to packet
XB.API_AddByte(pin)   ' Add a byte of pin number
XB.API_AddByte(state)   ' Add a byte of pin state
XB.API_txPacket (destAddr, XB.API_Packet, 3)
```

In ControlPin, the packet in which the data will be sent is cleared out (API_NewPacket). All bytes in the packet are set to 0 when cleared. The string and byte values of i, pin number, and state are added to the packet (API_AddStr or AddByte). API_txPacket is used to send the data to the correct address, the pointer for the packet is given, and the number of bytes to be sent is provided.
