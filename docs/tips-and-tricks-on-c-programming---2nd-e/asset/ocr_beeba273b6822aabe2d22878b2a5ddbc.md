```
{
    a [1] += 1 ;
    sum += a [f] ;
    a [f] = 0 ;
    f ++ ;
    l ++ ;
}
else if (c == '\n')
{
    a [1] += 1 ;
    l ++ ;
}
}
sum += a [f] ;
printf("%ld \d\n", sum, 1) ;
fseek (p, sum, 0) ;
while ((c = getc (p)) != -1)
{
    printf("%c", c) ;
}
}
```

# Explanation

To print the last n lines from a file, we have to find the location of the nth line from the end of the file. Then we can shift the file pointer to that position and we can easily print the contents of those n lines. To find the exact location, we read each character in the file starting from the first to the last. While checking each character, count of the number of new line characters along with storing number of characters present in each line in an array. When the counter reaches n, from that place onwards we go on calculating the sum from the first