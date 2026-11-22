```
{
    case 0:
    {
        DIGIT1 = 0;    // Disable digit 1
        D1 = Cnt/1000; // 1000s digit
        PORTD = Display(D1); // Send to PORTD
        DIGIT4 = 1;    // Enable digit 4
        flag = 1;
        break;
    }
    case 1:
    {
        DIGIT4 = 0;    // Disable digit 4
        D2 = Cnt % 1000;
        D3 = D2/100;   // 100s digit
        PORTD = Display(D3); // Send to PORTD
        DIGIT3 = 1;    // Enable digit 3
        flag = 2;
        break;
    }
    case 2:
    {
        DIGIT3 = 0;    // Disable digit 3
        D4 = D2 % 100;
        D5 = D4/10;    // 10s digit
        PORTD = Display(D5); // Send to PORTD
        DIGIT2 = 1;    // Enable digit 2
        flag = 3;
        break;
    }
    case 3:
    {
        DIGIT2 = 0;    // Disable digit 2
        D6 = D4 % 10;
        PORTD = Display(D6); // Send to PORTD
        DIGIT1 = 1;    // Enable digit 1
        flag = 0;
        break;
    }
    }
    if(INTCON.INT0IF == 1) // If external interrupt occurred
    {
        Cnt++;    // Increment event count
        INTCON.INT0IF = 0; // Clear ext interrupt flag
    }
}
// Start of MAIN Program
//
// void main()
{
```

Figure 6.4 cont'd