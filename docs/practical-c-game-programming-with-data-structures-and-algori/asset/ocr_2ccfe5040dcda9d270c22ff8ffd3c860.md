![](bbox=[0.22, 0.09, 0.75, 0.29])

![](bbox=[0.18, 0.3, 0.82, 0.66])

# Figure 10.4 - Updating neuron weights through backpropagation

What the process does is update each weight $w_{ij}$, which connects neuron $i$ in layer $l - 1$ to neuron $j$ in layer $l$, according to a formula derived from the gradient of the loss function with respect to that weight:

```
$w'_{ij} = w_{ij} + \eta * \delta_j * y_i$
```

where:

+   - $w'_{ij}$ is the new weight for the connection between neuron $i$ and neuron $j$.
+   - $w_{ij}$ is the old weight for the connection between neuron $i$ and neuron $j$.