Run your program. The result is shown in Figure 2-2.

![](bbox=[0.2, 0.12, 0.68, 0.38])

FIGURE 2-2: Diamond clarity count in each type.

Again, remember that diamond clarity is measured by how obvious inclusions are within the diamond: FL, IF, VVS1, VVS2, VS1, VS2, SI1, SI2, I1, I2, I3 (in order from best to worst: FL = flawless, I3= level 3 inclusions). Note that we had no flawless diamonds in our diamond database.

By this graph, we can see that the medium-quality diamonds SI1, VS2, and SI2 are most represented in our diamond dataset.

# Number of diamonds in each color type

I looked at clarity, now let's look at color type in our pile of diamonds. Using nano (or your favorite text editor), open up a file called Plot_CountColor.py and enter the following code (which generates Figure 2-3):

```
# Looking at the Shiny Diamonds

# import the pandas and numpy library
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

# Read the diamonds CSV file
# build a DataFrame from the data
df = pd.read_csv('diamonds.csv')

import matplotlib.pyplot as plt
```