
## SMS Basics

SMS is really a communications protocol designed to be used in Global System of Mobile Communications (GSM) mobile communication systems. This protocol was originally documented in the GSM standards more than twenty years ago. SMS uses the bandwidth normally reserved for telephony traffic control when not in use. This control channel is used for the phone to communicate to nearby towers, and provides a way for both towers and the phone to know everything is okay on the network. This channel is also needed for call setup, such as the message the tower sends to the phone when there is an incoming call. SMS was designed to also use these control channels so that it could be implemented without adding any expense or hardware for the carrier. The drawback is that messages are necessarily short, as the name suggests. Currently, SMS data is restricted to 140 bytes, or 160 7-bit characters (70 16-bit characters). SMS is now available on a wide range of networks, including 3G and 4G networks.

When a device sends an SMS message, it is sent to a Short Message Service Center (SMSC). The SMSC then forwards the message toward the intended recipient. This may mean passing it to another SMSC or directly to the recipient, depending on whether the sending and receiving device are on the same carrier network. SMSCs play the role of routers in IP networks, with one big exception. If a recipient is not reachable — for example, if their phone is turned off or they are somewhere out of the range of service — the SMSC queues the message for later delivery. SMS delivery is best effort, meaning there is no guarantee that a given message will reach its destination and no guarantee that no delays will occur.

SMS can deliver more than just text. Some providers allow over-the-air programming of devices using SMS messages. It is possible to send binary data such as ringtones and pictures or use SMS to alert when voicemails are received. iOS, in particular, uses SMS messages to provide information concerning visual voicemails and MMS.

The iPhone is actually composed of two processors: the main CPU, called the application processor, and a second CPU, called the baseband processor. The main CPU is the one that runs the iOS operating system kernel and all applications mentioned so far. The baseband processor runs a specialized real-time operating system that controls the mobile phone interface and handles all communication with the cellular phone network. (The baseband processor is covered in detail in Chapter 11.) For now, you need to know only that the baseband processor provides a way for the application processor to communicate with it. This communication takes place over multiple logical serial lines. On older iPhones, the actual software running on the application CPU communicates to the modem over these serial lines using the text-based GSM AT command set. These AT commands are used to control every aspect of the cellular phone network interface, including call control and SMS delivery.

When an SMSC delivers an SMS message to the modem of the iPhone, the modem communicates with the application processor via an unsolicited AT command result code. The result code consists of two lines of text. The first contains the result code and the number of bytes that follow on the next line. The second line contains the SMS message in hexadecimal representation. These AT command result codes are read by some version of the CommCenter process on the iPhone.

Exactly which process handles the communication is dependent on the hardware present on the iPhone. Inside the /System/Library/LaunchDaemons directory are two associated plist files called com.apple.CommCenter.plist and com.apple.CommCenterClassic.plist. Examining these (after converting to XML format using plutil) show they both have the label com.apple.CommCenter, however, they are limited to different hardware CommCenterClassic lists:

```
...
<key>LimitLoadToHardware</key>
<dict>
    <key>machine</key>
    <array>
        <string>iPhone1,2</string>
        <string>iPhone2,1</string>
        <string>iPhone3,1</string>
        <string>iPod2,1</string>
        <string>iPod2,2</string>
        <string>iPod3,1</string>
        <string>iPad1,1</string>
        <string>iPad1,1</string>
        <string>iPad2,1</string>
        <string>iPad2,2</string>
        <string>AppleTV2,1</string>
    </array>
</dict>
...
```

By way of comparison, CommCenter lists a different set of hardware:

```
...
<key>LimitLoadToHardware</key>
<dict>
    <key>machine</key>
    <array>
        <string>iPhone3,3</string>
        <string>iPhone4,1</string>
        <string>iPhone4,2</string>
        <string>iPad2,3</string>
        <string>iPad3,1</string>
        <string>iPad3,2</string>
        <string>iPad3,3</string>
</array>
</dict>
...
```

For simplicity this chapter examines CommCenterClassic.

## Focusing on the Protocol Data Unit Mode

The SMS specification has two modes in which a modem may operate, called SMS text mode and SMS Protocol Data Unit (PDU) mode. When acting in different modes, the syntax of SMS AT commands and the responses returned will differ. The biggest difference is that SMS text mode supports only text. For example, to send an SMS message, you would use something like this:

```
AT+CMGS="+852912134567"
Lame SMS text mode message
```

Because of this limitation, far fewer features are available in SMS text mode. Another problem with SMS text mode is that it is not as widely supported by modems.

For these reasons, this section focuses on SMS PDU mode. This provides you with a much larger (although compared to a browser, quite small) attack surface in which to look for bugs.

SMS messages exist in two formats. The SMS-SUBMIT format is used for messages sent from mobile devices to the SMSC, and the SMS-DELIVER format is used for messages sent from the SMSC to the mobile device. Because this section focuses on how iOS handles incoming messages, it concentrates on SMS-DELIVER messages.

Following is an example of an unsolicited AT result code for an SMS-DELIVER format in SMS PDU mode:

```
+CMT: ,30
079194710600404009194719646656F8000090108211421540
0BE8329BFD469799DC377D
```

The CMT result code is used for delivery of SMS messages in iOS. Now that you've seen what a message in SMS-DELIVER format looks like, this format is described in detail as we dissect this example.

The first byte is the length of the SMSC information, in this case 7 octets (bytes). These 7 octets (91947106004034) are further split. Of these, the first byte is the type of address of the SMSC, in this case 91, which means an international phone number. The remaining digits make up the actual SMSC number, +491760000443. Notice that each byte is nibble reversed. The next octet, 04, is the message header flags. The least significant two bits of this octet being zero indicate it is an SMS-DELIVER message. The one bit that is set indicates there are more messages to send. One other important bit discussed later in the “Using User Data Header Information” section is the UDHI bit, which is not set in this example.

Next up is the address of the sender. Like the address of the SMSC, these octets consist of a length, a type, and the data, as follows:

```
0D 91 947196466656F8
```

The difference is that the length is calculated as the number of semi-octets minus 3. A semi-octet can be thought of as a nibble (4 bits) if the data is considered as hexadecimal (0x9, 0x4, 0x71, 0x96, ...), or as a “character” in the ASCII representation (‘491769...’).

The next byte is the protocol identifier (TP-PID). This byte has various meanings depending on the bits that are set. Normally, this will be 00, which means that the protocol can be determined based on the address. The next byte is the data coding scheme (TP-DCS). This field indicates how the data of the SMS message is encoded. This includes whether the data is compressed, uses a 7-, 8-, or 16-bit alphabet, and also if the data is used as an indicator of some type (like voicemail). In this case, it is 00, which means the data is an uncompressed, 7-bit alert and should be displayed immediately.

The next 7 bytes are the timestamp of the message (TP-SCTS). The first byte is the year, the next the month, and so on. Each byte is nibble swapped. In this case, the message was sent some time on January 28, 2009.

The next byte is the user data length (TP-UDL). Because the TP-DCS field indicated 7-bit data, this is the number of septets of data that will follow. The remaining bytes are the 7-bit data for the message.

In this case, the bytes 8332F9EFD4697D9E3C77D decode to hellochellot.

Table 6-1 summarizes what you’ve seen so far.

## Table 6-1: PDU Information

| SIZE | FIELD |
| :--- | :--- |
| 1 byte | Length – SMSC |
| 1 byte | Type – SMSC |
| Variable | Data – SMSC |
| 1 byte | DELIVER |
| 1 byte | Length – Sender |
| 1 byte | Type – Sender |
| Variable | Data – Sender |
| 1 byte | TP-PID |
| 1 byte | TP-DCS |
| 7 bytes | TP-SCTS |
| 1 byte | TP-UDL |
| Variable | TP-UD |
