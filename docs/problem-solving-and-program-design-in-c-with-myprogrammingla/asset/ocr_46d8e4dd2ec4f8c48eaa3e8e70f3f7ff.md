```
current_state = start;
do {
    if (current_state == identifier) {
        printf("%s = Identifier\n");
        current_state = start;
    } else if (current_state == number) {
        printf("%s = Number\n");
        current_state = start;
    }
    scanf("%c", &transition_char);
    if (transition_char != ' ')
        printf("%s = transition_char);
    current_state = transition(current_state, transition_char);
} while (current_state != stop);
```

14. Harlan A. Brothers and John A. Knox discovered that as the value of x gets larger, the value of the expression ((2x + 1) / (2x - 1))^x gets closer and closer to e. Write a program that evaluates this expression for x = 1, 2, 3, and so on until the absolute difference between the expression's value and the value of e calculated by the library function exp is less than 0.000001. Display the value of x that causes your loop to exit along with both the final approximation of e and the value of e calculated by the exp function. Show seven decimal places.