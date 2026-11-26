```
import pandas as pd
import numpy as np
%matplotlib inline
plotdata = pd.DataFrame(np.random.randn(10, 3), columns=['A', 'B', 'C'])
```

```
plotdata.plot()
```

<matplotlib.axes._subplots.AxesSubplot at 0x9b29e80>

![](bbox=[0.24, 0.27, 0.63, 0.46])

In the code in the screenshot, we used an IPython magic command called %matplotlib inline1. This tells Matplotlib to automatically display output in the notebook. We then generate some random data into a DataFrame and use the plot method to display the data. You can change the type of the plot by using the kind keyword parameter. It accepts values of line, bar, barh, hist, box, kde, density, area, pie, scatter, and hexbin. If you execute plotdata.plot? in the notebook, you see the Help for that method.

Here is the same data plotted as a horizontal stacked bar.