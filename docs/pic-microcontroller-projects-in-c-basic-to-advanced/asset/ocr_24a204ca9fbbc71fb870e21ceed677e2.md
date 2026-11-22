```
```c
// Start of MAIN program
//
void main()
{
    unsigned char MyKey, i,j,op[10];
    unsigned long Cal, Op1, Op2;

    ANSELB = 0;          // Configure PORTB as digital
    ANSELC = 0;          // Configure PORTC as digital
    TRISB = 0;           // PORTB are outputs (LCD)
    TRISC = 0xF0;        // RC4-RC7 are inputs

    OpenXLCD(FOUR_BIT & LINES_5X7); // Initialize LCD
    while(BusyXLCD());   // Wait if the LCD is busy
    WriteCmdXLCD(DON);   // Turn Display ON
    while(BusyXLCD());   // Wait if the LCD is busy
    WriteCmdXLCD(0x06);  // Move cursor right
    putsXLCD("CALCULATOR"); // Display heading
    Delay_Seconds(2);    // 2 s delay
    LCD_Clear();         // Clear display

    // Program loop
    //
    for(;)               // Endless loop
    {
        MyKey = 0;
        Op1 = 0;
        Op2 = 0;

        LCD_Move(1,1);   // Move to row = 1,column = 1
        putrsXLCD("No1: "); // Display No1:
        while(1)         // Get first no
        {
            MyKey = getkeypad();
            if(MyKey == Enter)break; // IF ENTER pressed
            MyKey++;       // Key number pressed
            if(MyKey == 10)MyKey = 0; // If 0 key pressed
            putcXLCD(MyKey+'0');
            Op1 = 10 * Op1 + MyKey; // First number in Op1
        }

        LCD_Move(2,1);   // Move to row = 2,column = 1
        putrsXLCD("No2: "); // Display No2:
        while(1)         // Get second no
        {
            MyKey = getkeypad();
            if(MyKey == Enter)break; // IF ENTER pressed
            MyKey++;
```
```