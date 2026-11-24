# Figure 3.5: Graph of the SIN Activation Function

![](bbox=[0.12, 0.11, 0.94, 0.48])

The **ActivationSIN** function works with both negative and positive values. Additionally, the **ActivationSIN** function has a derivative and can be used with propagation training.

# ActivationSoftMax

The **ActivationSoftMax** activation function is an activation that will scale all of the input values so that their sum will equal one. The **ActivationSoftMax** activation function is sometimes used as a hidden layer activation function.

The activation function begins by summing the natural exponent of all of the neuron outputs.

```
double sum = 0;
for (int i = 0; i < d.length; i++)
{
    d[i] = BoundMath.Exp(d[i]);
    sum += d[i];
}
```