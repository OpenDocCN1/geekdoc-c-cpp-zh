```
// void Get_Data()
{
    unsigned char i, Cnt, flag;
    unsigned char Txt[3];

    i = 0;
    flag = 0;
    Cnt = 0;

    while(flag == 0)        // Read data
    {
        if(Uart1_Data_Ready() == 1)    // If UART has a character
        {
            Info[i] = Uart1_Read();    // Get the character
            if(i == 0)
            {
                LEN = Info[0];        // Get the data length
                Cnt = LEN + 1;
            }
            i++;

            if(i == Cnt)flag = 1;    // If no more data, exit the loop
        }
    }

    LCD_Cmd(_LCD_FIRST_ROW);        // Goto first row of LCD
    for(i=1; i < Cnt; i++)
    {
        ByteToHex(Info[i], Txt);    // Convert to hex
        Lcd_Out_CP(Txt);            // Display in hex
    }
}
```

```
// This function sends RAQ to the card and receives ATAQ response. The response is
// displayed on the LCD
//
void RAQ()
{
    unsigned char i, Cnt, flag, c;
    unsigned char Txt[3];

    WriteUart(0x04);        // Send IDN command
    WriteUart(0x02);        // Send length
    WriteUart(0x02);        // Send length
    WriteUart(0x07);        // Send length

    c = ReadUart();        // Read result code
    if(c == 0x80)
    {
```