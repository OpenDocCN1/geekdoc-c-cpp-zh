```
```java
System.out.print("Enter first integer: "); // prompt
int number1 = input.nextInt(); // read first number from user
System.out.print("Enter second integer: "); // prompt
int number2 = input.nextInt(); // read second number from user
if (number1 == number2) {
System.out.printf("%d == %d\n", number1, number2);
}
if (number1 != number2) {
System.out.printf("%d != %d\n", number1, number2);
}
if (number1 < number2) {
System.out.printf("%d < %d\n", number1, number2);
}
if (number1 > number2) {
System.out.printf("%d > %d\n", number1, number2);
}
if (number1 <= number2) {
System.out.printf("%d <= %d\n", number1, number2);
}
if (number1 >= number2) {
System.out.printf("%d >= %d\n", number1, number2);
} // end method main
} // end class Comparison
```
```

```
Enter first integer: 777
Enter second integer: 777
777 == 777
777 <= 777
777 >= 777
```

```
Enter first integer: 1000
Enter second integer: 2000
1000 != 2000
1000 < 2000
1000 <= 2000
```

```
Enter first integer: 2000
Enter second integer: 1000
2000 != 1000
2000 > 1000
2000 >= 1000
```

Fig. 2.15 | Compare integers using if statements, relational operators and equality operators. (Part 2 of 2.)