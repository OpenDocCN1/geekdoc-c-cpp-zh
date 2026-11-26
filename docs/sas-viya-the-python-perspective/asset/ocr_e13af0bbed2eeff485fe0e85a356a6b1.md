```
import cufflinks as cf
import numpy as np
import pandas as pd

cf.go_offline()

plotdata = pd.DataFrame(np.random.rand(10, 3), columns=['A', 'B', 'C'])
```

```
plotdata.iplot()
```

![](bbox=[0.18, 0.3, 0.85, 0.6])

In the code in the preceding screenshot, we import Cufflinks and use the go_offline function to indicate to Plotly that the plot is not to be published to the web. We then generate some random data just as in the preceding example. In this case, we use the iplot method on the DataFrame to plot the data.

Just as with the plot method, we can change the type of the plot using the kind parameter. In the following code, you see that we changed the plot to a bar chart with stacking enabled.