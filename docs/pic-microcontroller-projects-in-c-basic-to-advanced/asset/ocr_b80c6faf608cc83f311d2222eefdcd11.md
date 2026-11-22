```
```c
temp = UART1_Read();            // Read the received character
if(temp != 0x00)
{
    if(temp == 0x0A)
    {
        if(Buffer[Cnt-4] == 'C' & Buffer[Cnt-3] == 'M' & Buffer[Cnt-2] == 'D' &
           Buffer[Cnt-1] == 0x0D)
        {
            Response = CMD;
            Cnt = 0;
        }
        if(Buffer[Cnt-4] == 'A' & Buffer[Cnt-3] == 'O' & Buffer[Cnt-2] == 'K' &
           Buffer[Cnt-1] == 0x0D)
        {
            Response = AOK;
            Cnt = 0;
        }
        if(Buffer[Cnt-5] == 'D' & Buffer[Cnt-4] == 'o' & Buffer[Cnt-3] == 'n' &
           Buffer[Cnt-2] == 'e' & Buffer[Cnt-1] == 0x0D)
        {
            Response = IDone;
            Cnt = 0;
        }
        if(Buffer[Cnt-8] == 'C' & Buffer[Cnt-7] == 'O' & Buffer[Cnt-6] == 'N' &
           Buffer[Cnt-5] == 'N' & Buffer[Cnt-4] == 'E' & Buffer[Cnt-3] == 'C' &
           Buffer[Cnt-2] == 'T')
        {
            Response = CONN;
            Cnt = 0;
        }
        Cnt=0;
    }
    else
    {
        Buffer[Cnt] = temp;
        Cnt++;
    }
}
}
PIR1.RC1IF = 0;                 // Clear UART interrupt flag
}

// Send a command to the Bluetooth Module. The first argument is the command string
// to be sent to the Bluetooth module. The second argument is the Response expected
// from the module (can be CMD, AOK, END, or CONN)
// void Send_Command(char *msg, unsigned char Resp)
{
    do
    {
```
```

Figure 7.23 cont'd