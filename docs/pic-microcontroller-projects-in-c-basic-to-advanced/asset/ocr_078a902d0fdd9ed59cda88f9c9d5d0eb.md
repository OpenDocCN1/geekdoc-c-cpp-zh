```
Mmc_Fat_Append();
Get_Temperature();
Mmc_Fat_Write(temperature,9);
rec_size++;
LongTostr(rec_size,txt);
Newline();
Uart1_Write_Text("Saving record.");
Uart1_Write_Text(txt);
delay_ms(10000);
break;
case '3':
// Start the A/D converter, get temperature readings every
// 10 s, and then APPEND to the existing file
//
Uart1_Write_Text("Appending data to the existing file...");
Newline();
ret_status = Mmc_Fat_Assign(&filename,1); // Assign the file
if(ret_status)
{
Uart1_Write_Text("File does not exist - can not append...");
Newline();
Uart1_Write_Text("Try again...");
Newline();
}
else
{
//
// Read the temperature from A/D converter, format and save
//
for(i = 0; i < 100; i++)
{
Mmc_Fat_Append();
Get_Temperature();
Mmc_Fat_Write(temperature,9);
rec_size++;
LongTostr(rec_size,txt);
Newline();
Uart1_Write_Text("Appending new record.");
Uart1_Write_Text(txt);
delay_ms(10000);
}
break;
default:
Uart1_Write_Text("Wrong choice.Try again...");
}
}
```