3. Implement the following decision table using a multiple-alternative if statement. Assume that the wind speed is given as an integer.

| Wind Speed (mph) | Category |
|---|---|
| below 25 | not a strong wind |
| 25–38 | strong wind |
| 39–54 | gale |
| 55–72 | whole gale |
| above 72 | hurricane |

4. Write a multiple-alternative if statement to implement the following decision table that categorizes a systolic blood pressure reading (pressure as ventricles contract) as “normal,” “pre-hypertension,” or “hypertension.” Assume that the systolic blood pressure has been input as an integer.

| Systolic Blood Pressure | Category |
|---|---|
| 140 and higher | hypertension |
| 120–139 | pre-hypertension |
| under 120 | normal |

# 4.8 The switch Statement

The switch statement may also be used in C to select one of several alternatives. The switch statement is especially useful when the selection is based on the value of a single variable or of a simple expression (called the controlling expression). The value of this expression may be of type int or char, but not of type double.

EXAMPLE 4.20 Figure 4.13 shows a program that reads a ship’s serial number and displays the class of the ship. Each ship serial number begins with a letter indicating the class of the ship. The program first reads the first letter of a ship’s serial number into the char variable class and then displays that character.

The switch statement displays a message indicating the class of the ship. It implements the following decision table.

| Class ID | Ship Class |
|---|---|
| B or b | Battleship |
| C or c | Cruiser |
| D or d | Destroyer |
| F or f | Frigate |