```
char ch, filename[100],vowels = 0,numbers=0,specialsymb=0;
FILE *fptr;
printf("Enter the File name: ");
scanf("%s", filename);
fptr = fopen(filename, "r");
printf("Reading the content of [%s ]\n", filename);
while((ch = fgetc(fptr)) != EOF)
{
if(ch == 'a' || ch == 'A' || ch == 'e' || ch == 'E' || ch == 'i' || ch == 'I' || ch == 'o' || ch == 'O' ||
ch == 'u' || ch == 'U')
{
vowels++;
}
if(ch>=48 && ch<=57)
{
numbers++;
}
if((ch>=32 && ch<=47)||(ch>=58 && ch<=64)||(ch>=91 && ch<=96)||(ch>=123 &&
ch<=127))
{
specialsymb++;
}
printf("%c", ch);
}
printf("\n\n");
printf("NUMBER OF VOWELS: %hu \n", vowels);
printf("\n");
printf("NUMBER OF NUMBERS: %hu \n", numbers);
printf("\n");
printf("NUMBER OF SPECIAL SYMBOLS: %hu \n", specialsymb);
fclose(fptr);
return 0;
}
```