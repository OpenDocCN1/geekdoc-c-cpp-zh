![](bbox=[0.17, 0.08, 0.84, 0.3])

Figure 17.4 (a) ANN for an XOR gate, the synaptic weights are given in the text. There is one hidden layer consisting of two neurons, labelled \(h_1\) and \(h_2\), and there is one output neuron, \(o_1\). Here, \(h_1, h_2, o_1\), are activation potentials. (b) The truth table for an XOR gate. The problem is not linearly separable when only one neuron is used.

# 17.2 THE BACKPROPAGATION ALGORITHM

In the examples considered thus far, the weights for the ANNs have been given, but what if we are not given those weights? The backpropagation of errors algorithm is used to determine those weights. To illustrate the method, consider Figure 17.5 and use the transfer function \(\sigma(t)\), furthermore suppose that the biases \(b_1\) and \(b_2\) are constant. Suppose we wish to update weights \(w_2\) and \(w_1\).

Initially, random weights are chosen, data is fed forward through the network, and an error inevitably results. In this example, we use a mean squared error. Next, the backpropagation algorithm is used to update the weights in order to minimize the error. Thus, using the chain rule,

\(\frac{\partial Err}{\partial w_2} = \frac{\partial Err}{\partial y} \frac{\partial y}{\partial w_2} = \frac{\partial Err}{\partial y} \frac{\partial y}{\partial o_1} \frac{\partial o_1}{\partial w_2}.\)

and

\(\frac{\partial Err}{\partial w_2} = (y_t - y) \times \frac{\partial \sigma}{\partial o_1} \times \sigma(h_1),\)

![](bbox=[0.22, 0.73, 0.78, 0.88])

Figure 17.5 Simple ANN to illustrate the backpropagation algorithm, where Err represents the error and \(y_t\) is the target output.