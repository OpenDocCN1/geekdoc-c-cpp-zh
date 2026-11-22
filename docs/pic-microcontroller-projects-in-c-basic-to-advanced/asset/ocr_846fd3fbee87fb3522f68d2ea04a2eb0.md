```
// 13. Send dummy output to start clock and read data (Send 0x00)
// 14. Read low temperature into variable LSB
// 15. Disable TC72 data transfer (CE=0)
// 16. Copy high result into variable "result"
void Read_Temperature(void)
{
char dummy;
CE = 1; // Enable TC72
Send_To_TC72(0x80); // Send control write with A7=1
dummy = SSPBUF; // Clear BF flag
Send_To_TC72(0x11); // Set for one-shot operation
CE = 0; // Disable TC72
dummy = SSPBUF; // Clear BF flag
Delay_Ms(200); // Wait 200 ms for conversion
CE = 1; // Read MSB
Send_To_TC72(0x02); // Read MSB temperature address
dummy = SSPBUF; // Clear BF flag
Send_To_TC72(0x00); // Read temperature high byte
MSB = SSPBUF; // Save temperature and clear BF
Send_To_TC72(0x00); // Read temperature low byte
LSB = SSPBUF; // Save temperature and clear BF
CE = 0; // Disable TC72
result = MSB;
}
```

```
// This function formats the temperature for displaying on the LCD.
// We have to convert to a string to display on the LCD.
// Only the positive MSB is displayed in this version of the program
void Format_Temperature(char *tmp)
{
itoa(tmp,result,10); // Convert integer to ASCII
}
```

```
// This function clears the LCD, homes the cursor and then displays the
// temperature on the LCD
void Display_Temperature(char *d)
{
LCD_Clear(); // Clear LCD and home cursor
putsXLCD(d);
}
```