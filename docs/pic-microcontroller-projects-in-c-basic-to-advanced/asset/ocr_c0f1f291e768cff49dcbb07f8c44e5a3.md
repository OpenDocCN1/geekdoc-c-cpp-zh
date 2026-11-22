```
Lcd_Cmd(_LCD_CURSOR_OFF);    // Disable cursor
Lcd_Cmd(_LCD_CLEAR);         // Clear LCD
Lcd_Out(1,8,"RFID");         // Display heading on LCD
Delay_Ms(1000);
Lcd_Cmd(_LCD_CLEAR);         // Wait 1 s for the display
//
// Request short info (IDN) about the CR95HF chip
//
// Request short info:
Delay_Ms(2000);              // Wait 2 s
Lcd_Cmd(_LCD_CLEAR);
//
// Select the protocol used (14443 Type A)
//
Select_Protocol_14443();
Delay_Ms(2000);              // Wait 2 s
Lcd_Cmd(_LCD_CLEAR);
//
// Send RAQ and get ATAQ
//
RAQ();
Delay_ms(1000);
Lcd_Cmd(_LCD_CLEAR);
//
// Read the Tag UID
//
UID();
for(;)                       // Wait here forever
{
}
}
```

# Figure 7.36
cont'd

![](bbox=[0.3, 0.61, 0.72, 0.78])

# Figure 7.37: Displaying ID of the CR95HF Chip.

The next step is to select the RF communication protocol to be used. Function Select_Protocol_14443 is called for this purpose. In this example, ISO/IEC 14443-A protocol is used. The command to set a protocol is 0x02. The protocol code for the required protocol is 0x02, and the parameter is 0x00, which is the recommended setting to