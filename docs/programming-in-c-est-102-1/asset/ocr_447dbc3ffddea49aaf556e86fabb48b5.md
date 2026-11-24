```
fwrite(&num, sizeof(struct threeNum), 1, fptr);
}
fclose(fptr);
// Printig the values after appending
printf("Display the values After Appending\n");
fptr = fopen("ece1.dat","rb");
for(n = 1; n < 10; n++)
{
fread(&num, sizeof(struct threeNum), 1, fptr);
printf("n1: %d\t n2: %d\t n3: %d\n", num.n1, num.n2, num.n3);
}
fclose(fptr);
return 0;
}
```

# OUTPUT

```
Display the values Before Appending
n1: 1 n2: 5 n3: 6
n1: 2 n2: 10 n3: 12
n1: 3 n2: 15 n3: 18
n1: 4 n2: 20 n3: 24
Display the values After Appending
n1: 1 n2: 5 n3: 6
n1: 2 n2: 10 n3: 12
n1: 3 n2: 15 n3: 18
n1: 4 n2: 20 n3: 24
n1: 5 n2: 25 n3: 30
n1: 6 n2: 30 n3: 36
n1: 7 n2: 35 n3: 42
n1: 8 n2: 40 n3: 48
n1: 9 n2: 45 n3: 54
```