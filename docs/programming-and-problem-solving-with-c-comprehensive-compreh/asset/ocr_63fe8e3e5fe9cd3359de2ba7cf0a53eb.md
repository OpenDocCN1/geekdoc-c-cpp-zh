# # Health Profile

**PROBLEM:** Your grandmother has just come back from the doctor's office and is confused about all the numbers that were used to evaluate her health. The nurse weighed her, took her blood pressure, noted her cholesterol levels from her lab work, and told her to sit down, because the doctor would be in to see her shortly. After half an hour the doctor came in, looked at your grandmother's chart, smiled, and said she was fine. In looking over the report she gave your grandmother, you realize that there could be a market for a program that explains this information to patients. You have a project due in your software engineering class, so you decide to write the program to do exactly that.

Before you can state the input and output from this program, you need to go to the Web and do some research. You find that there are two important types of cholesterol: high-density lipoprotein (HDL; good) and low-density lipoprotein (LDL; bad). The ratio of the two is also important. You find several references that give you interpretations for a range of HDL and LDL values.

The interpretation of your weight depends on a ratio of your weight to your size as represented in the body mass index (BMI). Good! You already have a program to calculate the BMI. Blood pressure is made up of two values: systolic and diastolic. When talking about blood pressure, the readings are usually given as “something” over “something,” such as 120/80. The first value is the systolic pressure, and the second value is the diastolic pressure. Now, you have enough information to determine the input.

**INPUT:** Patient's name, HDL, LDL, weight in pounds, height in inches, systolic pressure, and diastolic pressure.

**OUTPUT:** Patient's name, each of the input values, and interpretations of the cholesterol, weight, and blood pressure readings are written on file “Profile.”

**DISCUSSION:** The decomposition of this problem into tasks is very straightforward. The data values are prompted for, entered, and evaluated. The only question is whether to enter the data all at once and evaluate it or whether to have each evaluation module enter its own data. The principle of information hiding suggests that we embed the data-gathering process within the modules that evaluate the data. Here are the interpretations you found on the Web concerning cholesterol:

| HDL | Interpretation |
| --- | --- |
| < 40 | Too low |
| ≥ 40 and < 60 | Is okay |
| ≥ 60 | Excellent |