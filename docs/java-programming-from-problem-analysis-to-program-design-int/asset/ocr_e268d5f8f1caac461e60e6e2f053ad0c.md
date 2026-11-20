```
case 3;
case 4;
case 5:
    System.out.println(n);
    break;
case 0:
    System.out.println();
    break;
}
```

```
d.
switch (n % 10)
{
    case 0:
    case 2:
    case 4:
    case 6:
    case 8:
        System.out.println("Even");
        break;
    case 1:
    case 3:
    case 5:
    case 7:
        System.out.println("Odd");
        break;
}
```

20. Suppose the input is 5. What is the value of alpha after the following Java code executes? (Assume that alpha is an int variable and console is a Scanner object initialized to the keyboard.)

```
alpha = console.nextInt();
switch (alpha)
{
    case 1:
    case 2:
        alpha = alpha + 2;
        break;
    case 4:
        alpha++;
    case 5:
        alpha = 2 * alpha;
    case 6:
        alpha = alpha + 5;
        break;
    default:
        alpha--;
}
```