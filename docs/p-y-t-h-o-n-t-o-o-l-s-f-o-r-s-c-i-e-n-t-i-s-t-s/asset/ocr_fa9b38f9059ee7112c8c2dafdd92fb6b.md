and like this for the object-oriented style:

```
fig.suptitle('Martian Goethite, Hematite, and Jarosite Distributions')
```

# 8. This solution uses the object-oriented style:

```
In [64]: # Create dummy datasets:
    ...: x = np.random.normal(0, 1, 50).cumsum()
    ...: y = np.random.normal(0, 1, 50).cumsum()
    ...: z = np.random.normal(0, 1, 50).cumsum()
    ...:
    ...: # Make list of datasets and titles:
    ...: data = [x, y, z]
    ...: titles = ['Data X', 'Data Y', 'Data Z']
    ...:
    ...: # Create subplots:
    ...: fig, axs = plt.subplots(1, 3)
    ...: fig.tight_layout()
    ...:
    ...: # Loop through subplots and plot data using black crosses:
    ...: for i, ax in enumerate(axs):
    ...:     ax.set_title(titles[i])
    ...:     ax.plot(data[i], 'k+')
```

![](bbox=[0.26, 0.46, 0.75, 0.7])

> NOTE Your plot will look different because the data is randomly generated.

# 9. This solution uses the object-oriented style:

```
import numpy as np
import matplotlib.pyplot as plt
%matplotlib notebook

fig, ax = plt.subplots()

for _ in range(30):
```