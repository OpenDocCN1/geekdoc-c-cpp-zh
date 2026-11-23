```
void setup()
{
    float unrounded = 3.168;
    int decimals = 2;
    float rounded;

    rounded = roundPlaces(unrounded, decimals);
    println(unrounded + " --> " + rounded);
}

float roundPlaces(float numberToRound, int places)
{
    float result;
    result = round(numberToRound * pow(10, places)) / pow(10, places);
    return result;
}
```

When we run this program, both the unrounded float value and the same value rounded to the specified number of decimal places are displayed in the console:

3.168 --> 3.17

If we wish to make this program interactive, so that the user can enter the number to be rounded and the number of decimal places, we can add

```
import static javax.swing.JOptionPane.*;

void setup()
{
    String input;
    String output;
    float unrounded;
    int decimals;
    float rounded;

    char rightArrow = char(8594);

    input = showInputDialog("Enter a number to be rounded:");
    unrounded = float(input);

    input = showInputDialog("Enter a number of decimal places");
    decimals = int(input);

    rounded = roundPlaces(unrounded, decimals);

    output = unrounded + " " + rightArrow + " " + rounded;
    showMessageDialog(frame, output);
}
```