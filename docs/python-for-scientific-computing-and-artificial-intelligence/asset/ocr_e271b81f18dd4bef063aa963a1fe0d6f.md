![](bbox=[0.15, 0.08, 0.85, 0.52])

Figure 3.5 An animation of the curve $y = \sin(\omega t)$ as the parameter varies, $0 \le \omega \le 5$.

```
# Program_3b.ipynb: Interactive plots with Python.
# Run notebook in Google Colab.
from __future__ import print_function
from ipywidgets import interact, interactive, fixed, interact_manual
import ipywidgets as widgets

%matplotlib inline
from ipywidgets import interactive
import matplotlib.pyplot as plt
import numpy as np
# Interactive plot showing amplitude, frequency, phase and vertical shift.
def f(A, B, C, D):
    plt.figure(2)
    t = np.linspace(-10, 10, num=1000)
    plt.plot(t, A * np.sin(B * (t + C)) + D)
    plt.ylim(-8, 8)
```