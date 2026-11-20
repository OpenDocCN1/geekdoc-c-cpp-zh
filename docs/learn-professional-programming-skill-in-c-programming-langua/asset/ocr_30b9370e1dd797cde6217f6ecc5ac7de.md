```
else
cout<<x<<" ";
}
getch();
return 0;
}
```

The output of the above program is 1 2 3 4 6 7 8 9 10. In the program the initial value of the loop variable x is 1 and final value of the loop variable x is 10. When loop starts iteration then it prints values from 1 to 4 and when the loop variable reaches to value 5 then the condition of the if statement become true that is (x==5), the continue statement then skips the execution of the current iteration that is iteration 5 and skips value 5 and then starts execution of the next iteration of the loop. The loop then executes the next iterations from iteration 6 to iteration 10 and prints values from 6 to 10.

# Program # 21

| Write a program that skips the similar values of a nested loop and prints the remaining dissimilar values. |
|---|
| #include<iostream><br>#include<conio.h><br>using namespace std;<br>int main()<br>{<br>int i, j;<br>for(i = 1; i <= 3; i++)<br>{<br>for(j = 1; j <= 3; j++)<br>{<br>if(i == j)<br>continue;<br>else<br>cout<<i<<"<"<<j<<" ";<br>}<br>}<br>getch();<br>return 0;<br>} |