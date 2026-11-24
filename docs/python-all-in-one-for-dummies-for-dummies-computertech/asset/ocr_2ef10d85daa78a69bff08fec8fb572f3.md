| Column Header | Type of Data | Description |
| :--- | :--- | :--- |
| clarity | Text | How obvious inclusions are within the diamond: (in order from best to worst, FL = Flawless, I3= level 3 inclusions) FL,IF, VVS1, VVS2, VS1, VS2, SI1, SI2, I1, I2, I3 |
| depth | Numeric | Depth %: The height of a diamond, measured from the culet to the table, divided by its average girdle diameter |
| table | Numeric | Table %: The width of the diamond's table expressed as a percentage of its average diameter |
| price | Numeric | The price of the diamond |
| x | Numeric | Length mm |
| y | Numeric | Width mm |
| z | Numeric | Depth mm |

If you were to use this as a training set for a machine-learning program, you would see a program using NumPy and TensorFlow very similar to the one we show you in Book 4. In this chapter, we are going to show you a set of simple pandas-based data analysis to read our data and ask some questions.

I'm going to use a DataFrame in pandas (a 2D-labeled data structure with columns that can be of different types). The Panels data structure is a 3D container of data. I am sticking with DataFrames in this example because DataFrames makes it easier to visualize 2D data.

If you are installing NumPy and pandas on the Raspberry Pi, use these commands:

```
sudo apt-get install python3-numpy
sudo apt-get install python3-pandas
```

Now it is time for an example.

Using nano (or your favorite text editor), open up a file called FirstDiamonds.py and enter the following code:

```
# Diamonds are a Data Scientist's Best Friend

import the pandas and numpy library
import numpy as np
import pandas as pd

# read the diamonds CSV file
```