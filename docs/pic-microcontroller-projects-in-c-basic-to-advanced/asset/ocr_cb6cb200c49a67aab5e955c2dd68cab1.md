```
Lon[0] = buffer[13];       // Get longitude Degrees
Lon[1] = buffer[14];
Lon[2] = buffer[15];
Lon[3] = 178;              // Degree character
for(i = 4; i < 6; i++)Lon[5+i] = buffer[16+i]; // Get longitude minutes
Lon[11] = buffer[25];      // Get longitude direction
Lon[12] = 0;               // Terminate the string
Lcd_Cmd(_LCD_CLEAR);       // Clear LCD
Lcd_Out(1,1,"LAT=");       // Display LAT+
Lcd_Out_Cp(Lat);           // Display the latitude
Lcd_Out(2,1,"LON=");       // Display LON+
Lcd_Out_Cp(Lon);           // Display the longitude
}
else                       // If invalid data
{
  Lcd_Cmd(_LCD_CLEAR);     // Clear LCD
  Lcd_Out(1,1,"INVALID DATA"); // Display INVALID DATA
}
Delay_Ms(2000);            // Wait 2 s
}
```

# Figure 6.94 cont'd

At the beginning of the loop, the buffer that will hold the GPS data is cleared. The program then reads data from the GPS and looks for the string "$GPGLL.". When this string is detected, the Uart1_Read_Text function is used to read data from the GPS until the delimiting character "*" is detected (this character is at the end of the $GPGLL sentence just before the checksum). The buffer at this point contains all the parameters of the sentence $GPGLL, starting from the latitude parameter. The remainder of the program extracts the latitude and longitude parameters and loads into two string arrays called LAT and LON, respectively. These arrays are then displayed on the LCD after adding the degree sign and spaces at appropriate points.

Note that the code to detect the NMEA sentence "GPGLL," could have been done using the following two lines. Although the code seems to be smaller, it requires a very large buffer size (e.g. ≥ 1000 characters) since all the generated NMEA sentences will be read until the "$GPGLL." is detected as the delimiter:

```
Uart1_Read_Text(buffer, "$GPGLL.", 255);   // Read until "$GPGLL." detected
Uart1_Read_Text(buffer, "**", 255);         // Read until "**" detected
```

The program checks the NMEA sentence validity every second, and if the sentence is not valid, the message INVALID DATA is displayed. The program assumes that the width of the parameters in the "$GPGLL." sentence have fixed sizes. Although this is the case with