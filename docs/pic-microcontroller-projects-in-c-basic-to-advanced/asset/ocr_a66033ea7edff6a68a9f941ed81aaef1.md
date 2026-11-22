```
UART1_Write(0x00);
Delay_Ms(500);
}while(Response != Resp);
}
```

The first argument is the command string, while the second argument is the expected response from the module. The last command to send is the “--”, which exits from the command mode and waits for a connection from the master. Once a connection is established, the program waits until data are received from the master (until variable Data_Received becomes 1). The received text message in character array Txt is displayed on the second row of the LCD. Txt is then cleared, ready for then next message to be received.

Commands and data are received inside the UART data receive interrupt service routine (ISR). At the beginning of the ISR, the program checks to see whether or not the cause of the interrupt is actually the UART data reception. If this is the case, the received data are stored in variable temp. If we are in the command mode (Command_Mode = 1), then the received character must form part of the command response, and this character is stored in character array Buffer. After receiving four characters, the program checks to see if the received response is “CONN”, and if so, the Response is set to CONN; otherwise, two more characters are received and the program checks to see if the response is one of “CMD”, “AOK”, or “END”, followed by carriage-return (0x0D) and line-feed (0x0A) characters. The correct response is returned to the main program. If we are in the data mode (Command_Mode = 0), then the received character in temp is copied to character array Txt. If the end of data is detected (0x0D), then a NULL character is inserted at the end of Txt to turn it into a string.

The responses to various commands are as follows:

| Command | Response |
| :--- | :--- |
| $$$ | CMD<cr><lf> |
| SN<cr> | AOK<cr><lf> |
| SO<cr> | AOK<cr><lf> |
| SM<cr> | AOK<cr><lf> |
| SA<cr> | AOK<cr><lf> |
| SP<cr> | AOK<cr><lf> |
| --<cr> | END<cr><lf> |

# Testing the Program

In this section, we shall see how we can connect to a PC master device and receive a message from the PC and then display this message on the LCD. In this test, a Windows 7 PC is used.

+   - Make sure the Bluetooth adapter on the PC is turned on and the PC is set so that Bluetooth device can find the computer (open “Bluetooth Devices” in the hidden icons in the status bar and then “Open Settings” and configure as necessary if this is not the case).
+   - Compile and run the program. You should see the message “Connecting” on the LCD.