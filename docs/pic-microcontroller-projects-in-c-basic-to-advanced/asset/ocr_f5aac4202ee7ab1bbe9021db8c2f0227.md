```
while(flag == 0)        // Read the data bytes
{
  if(Uart1_Data_Ready() == 1)
  {
    Info[i] = Uart1_Read();
    if(i == 0)
    {
      LEN = Info[0];        // Store the length
      Cnt = LEN + 1;
    }
    i++;
    if(i == Cnt)flag = 1;  // All data read, terminate loop
  }
}

LCD_Cmd(_LCD_FIRST_ROW);    // To first row of the LCD
for(i=1; i < Cnt; i++)Lcd_Chr_Cp(Info[i]);  // Write short info to LCD
for(i=0; i < Cnt; i++)Info[i] = 0;          // Clear buffer
}
```

```
// This function selects protocol 14443 Type A
void Select_Protocol_14443()
{
  unsigned char c;

  WriteUart(0x02);        // Send Select Protocol command
  WriteUart(0x02);        // Send length
  WriteUart(0x02);
  WriteUart(0x00);        // Send protocol 14443 Type A

  // Get result code (must be 0x00)
  c = ReadUart();         // Get result code
  LEN = ReadUart();       // get length

  if(c != 0x00)           // If error, abort
  {
    Lcd_Out(1,1,"Protocol Error");
    while(1);
  }
  else
    Lcd_Out(1,1,"Protocol Selected");
}
```

```
// This function reads the data length and then reads all the data and displays on the
// LCD in hexadecimal format
```

# Figure 7.36
cont'd