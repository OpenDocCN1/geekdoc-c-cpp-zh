```
//
// This function creates milliseconds delay. The argument specifies the delay time in ms
//
void Delay_Ms(unsigned int ms)
{
    unsigned int i;
    for(i = 0 ; i < ms; i++)__delay_ms(1);
}
```

```
// This function creates 18 cycles delay for the xlcd library
void DelayFor18TCY( void )
{
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop(); Nop(); Nop();
    Nop(); Nop();
    return;
}
```

```
// This function creates 15 ms delay for the xlcd library
void DelayPORXLCD( void )
{
    __delay_ms(15);
    return;
}
```

```
// This function creates 5 ms delay for the xlcd library
void DelayXLCD( void )
{
    __delay_ms(5);
    return;
}
```

```
// This function clears the screen
void LCD_Clear()
{
    while(BusyXLCD());
    WriteCmdXLCD(0x01);
}
```