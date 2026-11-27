```
// show box bottom
placeCursor(screen, endRow, endCol+width-1);
putchar('\'');
}

/*--------------------------------------------------*
 * Pause 3/4 second between boxes displayed       *
 *--------------------------------------------------*/
sleep(1);
placeCursor(screen, 20, 0); // Move cursor out of the way
return 0;
}

/*--------------------------------------------------*
 * placeCursor                                    *
 *--------------------------------------------------*/
void placeCursor(SCREEN *screen, int row, int col)
{
    COORD position; // row/col is a pair of X and Y coordinates
    position.Y = row;
    position.X = col;
    SetConsoleCursorPosition(screen, position);
}

/*--------------------------------------------------*
 * printStars                                     *
 *--------------------------------------------------*/
void printStars(int numStars)
{
    for (int star = 1; star <= numStars; star++)
        putchar('\'');
    cout << endl;
}

} // end of while
} // end of main
```

# Program Output

![](bbox=[0.05, 0.58, 0.85, 0.72])

# Creating a Screen Input Form

Program 7-19 is fun to run, but Program 7-20 demonstrates a more practical application of positioning the cursor on the screen. Instead of prompting the user to input a series of entries one at a time, we can design a screen input form. This more professional-looking way of getting input from the user involves creating