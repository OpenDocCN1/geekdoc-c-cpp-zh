```
{
    unsigned char MyKey, j, op[12];
    unsigned long Calc, Op1, Op2;
    char *lcd;

    ANSELB = 0;     // Configure PORTB as digital
    ANSELC = 0;     // Configure PORTC as digital
    TRISB = 0;      // PORTB are outputs (LCD)
    TRISC = 0xF0;   // RCA4-RC7 are inputs

    Keypad_Init();  // Initialize keypad library

    // Configure LCD
    //
    Lcd_Init();     // Initialize LCD
    Lcd_Cmd(_LCD_CLEAR);
    Lcd_Out(1,1,"CALCULATOR"); // Display CALCULATOR
    Delay_ms(2000);   // Wait 2 s
    Lcd_Cmd(_LCD_CLEAR); // Clear display

    // Program loop
    //
    for(;;) {       // Endless loop
    {
        MyKey = 0;
        Op1 = 0;
        Op2 = 0;

        Lcd_Out(1,1,"No1: ");   // Display No1:
        while(1) {      // Get first no
        {
            do
            MyKey = Keypad_Key_Click();
            while(!MyKey);

            while(MyKey);     // If ENTER pressed
            if(MyKey == Enter)break;
            if(MyKey == 10)MyKey = 0;   // If 0 key pressed
            Lcd_Chr_Cp(MyKey + '0');
            Op1 = 10 * Op1 + MyKey; // First number in Op1
        }

        Lcd_Out(2,1,"No2. ");   // Display No2:
        while(1) {      // Get second no
        {
            do
            MyKey = Keypad_Key_Click();
            while(!MyKey);

            while(MyKey);     // If ENTER pressed
            if(MyKey == Enter)break;
            if(MyKey == 10)MyKey = 0;   // If 0 key pressed
            Lcd_Chr_Cp(MyKey + '0');
            Op2 = 10 * Op2 + MyKey; // Second number in Op2
        }
    }
}
```

# Figure 6.14 cont'd